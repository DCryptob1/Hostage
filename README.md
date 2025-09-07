// hostage.js
// Hostage - single-file minimal exchange (frontend + backend + wallet + engine)
// NOT FOR PRODUCTION. For learning/prototyping only.

const express = require('express');
const bodyParser = require('body-parser');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(bodyParser.json());

// -------------------------
// In-memory matching engine
// -------------------------
let nextId = 1;
const bids = []; // buy orders (desc)
const asks = []; // sell orders (asc)

function sortBooks() {
  bids.sort((a,b)=> b.price - a.price);
  asks.sort((a,b)=> a.price - b.price);
}

function insertOrder(order){
  order.id = nextId++;
  order.remaining = order.amount;
  order.created = Date.now();
  if(order.side === 'buy') bids.push(order);
  else asks.push(order);
  sortBooks();
  return match();
}

function match(){
  const trades = [];
  while(bids.length && asks.length && bids[0].price >= asks[0].price){
    const b = bids[0];
    const a = asks[0];
    const qty = Math.min(b.remaining, a.remaining);
    const price = a.price; // price-time priority (use taker price)
    trades.push({
      price,
      amount: qty,
      buyId: b.id,
      sellId: a.id,
      timestamp: Date.now()
    });
    b.remaining -= qty; a.remaining -= qty;
    if(b.remaining <= 0) bids.shift();
    if(a.remaining <= 0) asks.shift();
  }
  return trades;
}

function getBook(){
  // expose top 10
  const bidsOut = bids.slice(0,10).map(o => ({price:o.price, amount:o.remaining}));
  const asksOut = asks.slice(0,10).map(o => ({price:o.price, amount:o.remaining}));
  return {bids: bidsOut, asks: asksOut};
}

// simple order history (just keeps recent)
const tradesHistory = [];
function recordTrades(trs){
  for(const t of trs){
    tradesHistory.unshift(t);
    if(tradesHistory.length > 200) tradesHistory.pop();
  }
}

// -------------------------
// Dummy wallet service (in-memory)
// -------------------------
const balances = { 'alice': 1000, 'bob': 1000, 'hostage': 0 };

app.get('/api/balance/:user', (req,res)=>{
  const u = req.params.user || 'guest';
  res.json({user: u, balance: balances[u] || 0});
});

app.post('/api/deposit', (req,res)=>{
  // simulated deposit: {user, amount}
  const {user, amount} = req.body;
  if(!user || !amount || amount <= 0) return res.status(400).json({error:'bad request'});
  balances[user] = (balances[user]||0) + Number(amount);
  return res.json({ok:true, user, balance: balances[user]});
});

app.post('/api/withdraw', (req,res)=>{
  const {user, amount} = req.body;
  if(!user || !amount || amount <= 0) return res.status(400).json({error:'bad'});
  const bal = balances[user] || 0;
  if(amount > bal) return res.status(400).json({error:'insufficient'});
  balances[user] = bal - amount;
  // In real app: create and sign on-chain tx with HSM
  return res.json({ok:true, user, remaining: balances[user]});
});

// -------------------------
// Exchange API endpoints
// -------------------------
app.get('/api/ping', (req,res)=> res.json({ok:true, now: Date.now()}));

app.get('/api/book', (req,res)=> {
  res.json(getBook());
});

app.get('/api/trades', (req,res)=>{
  res.json(tradesHistory.slice(0,50));
});

app.post('/api/order', (req,res)=>{
  try{
    const {side, price, amount, user} = req.body;
    if(!side || !price || !amount) return res.status(400).json({error:'bad request'});
    // optional: check user balance for buy orders (very naive)
    if(side === 'buy'){
      // require enough balance in user wallet: price * amount
      if(!user) return res.status(400).json({error:'provide user for buy'});
      const cost = Number(price) * Number(amount);
      if((balances[user] || 0) < cost) return res.status(400).json({error:'insufficient balance'});
      // lock funds by deducting immediately (naive)
      balances[user] = balances[user] - cost;
      balances['hostage'] = (balances['hostage']||0) + cost; // hostage holds until settlement
    } else {
      // sell: require seller to have the asset (not implemented asset balances here)
      // For prototyping, skip
    }
    const trades = insertOrder({side, price: Number(price), amount: Number(amount), user: user || 'guest'});
    if(trades.length) {
      // simple settlement: pay seller from hostage funds (naive)
      for(const t of trades){
        // find buyer and seller orders from ids (inefficient search)
        const buy = findOrderById(t.buyId);
        const sell = findOrderById(t.sellId);
        // simple settlement logic: if buy existed and had reserved funds in 'hostage'
        if(buy && sell){
          const value = t.price * t.amount;
          // credit seller's balance
          balances[sell.user] = (balances[sell.user] || 0) + value;
          // reduce hostage funds (already collected from buyer)
          balances['hostage'] = (balances['hostage']||0) - value;
        }
      }
      recordTrades(trades);
    }
    return res.json({ok:true, trades});
  }catch(e){ console.error(e); return res.status(500).json({error:'server error'}); }
});

function findOrderById(id){
  // search in bids/asks currently (note matched orders may be removed already)
  for(const o of bids) if(o.id === id) return o;
  for(const o of asks) if(o.id === id) return o;
  // also search recent trades? omitted - this is prototyping only
  return null;
}

// -------------------------
// Serve frontend (single HTML with React via CDN)
// -------------------------
app.get('/', (req,res)=>{
  res.setHeader('Content-Type', 'text/html; charset=utf-8');
  res.send(`<!doctype html>
  <html>
    <head>
      <meta charset="utf-8" />
      <title>Hostage (dev)</title>
      <meta name="viewport" content="width=device-width, initial-scale=1" />
      <style>
        body { font-family: system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial; padding: 16px; }
        .container { max-width: 1000px; margin: 0 auto; display: grid; grid-template-columns: 1fr 360px; gap: 20px; }
        .card { padding: 12px; border: 1px solid #ddd; border-radius: 8px; background: #fff; }
        input, select { padding: 8px; margin: 6px 0; width: 100%; box-sizing: border-box; }
        button { padding: 8px 12px; margin-top: 8px; cursor: pointer; }
        h1 { margin: 0 0 8px 0; }
        .flex { display:flex; gap:8px; align-items:center; }
        .small { font-size: 13px; color:#555; }
        .book-col { max-height: 300px; overflow:auto; }
      </style>
    </head>
    <body>
      <h1>Hostage — Dev Exchange</h1>
      <div class="small">Simple in-memory engine • NOT FOR PRODUCTION</div>
      <div style="height:12px"></div>
      <div class="container">
        <div>
          <div class="card">
            <h3>Orderbook</h3>
            <div style="display:flex; gap:12px;">
              <div style="flex:1;">
                <h4>Bids</h4>
                <div id="bids" class="book-col"></div>
              </div>
              <div style="flex:1;">
                <h4>Asks</h4>
                <div id="asks" class="book-col"></div>
              </div>
            </div>
          </div>

          <div style="height:12px"></div>

          <div class="card">
            <h3>Recent trades</h3>
            <div id="trades" class="book-col"></div>
          </div>
        </div>

        <div>
          <div class="card">
            <h3>Place Order</h3>
            <label class="small">User (alice/bob)</label>
            <input id="user" value="alice" />
            <label class="small">Side</label>
            <select id="side"><option value="buy">Buy</option><option value="sell">Sell</option></select>
            <label class="small">Price</label>
            <input id="price" placeholder="e.g., 10" />
            <label class="small">Amount</label>
            <input id="amount" placeholder="e.g., 1" />
            <div style="display:flex; gap:8px;">
              <button id="place">Place Order</button>
              <button id="faucet">Give 100 to user</button>
            </div>
            <div style="height:8px"></div>
            <div class="small">Balance: <span id="bal">-</span></div>
          </div>

          <div style="height:12px"></div>

          <div class="card">
            <h3>Wallet</h3>
            <div class="small">Deposit (simulated)</div>
            <div style="display:flex; gap:8px;">
              <input id="depUser" placeholder="user" />
              <input id="depAmt" placeholder="amount" />
              <button id="depBtn">Deposit</button>
            </div>
            <div style="height:8px"></div>
            <div class="small">Withdraw (simulated)</div>
            <div style="display:flex; gap:8px;">
              <input id="wdUser" placeholder="user" />
              <input id="wdAmt" placeholder="amount" />
              <button id="wdBtn">Withdraw</button>
            </div>
          </div>

        </div>
      </div>

      <script src="https://unpkg.com/axios/dist/axios.min.js"></script>
      <script>
        const api = axios.create({ baseURL: '/api' });

        async function refreshBook(){
          try{
            const r = await api.get('/book');
            const bids = r.data.bids || [];
            const asks = r.data.asks || [];
            document.getElementById('bids').innerHTML = bids.map(b=> '<div>'+b.price+' × '+b.amount+'</div>').join('');
            document.getElementById('asks').innerHTML = asks.map(a=> '<div>'+a.price+' × '+a.amount+'</div>').join('');
          }catch(e){ console.error(e) }
        }

        async function refreshTrades(){
          try{
            const r = await api.get('/trades');
            const t = r.data || [];
            document.getElementById('trades').innerHTML = t.map(x => '<div>'+ (new Date(x.timestamp)).toLocaleTimeString() + ' • ' + x.amount + '@'+x.price +'</div>').join('');
          }catch(e){ console.error(e) }
        }

        async function refreshBal(user){
          try{
            const r = await api.get('/balance/' + encodeURIComponent(user));
            document.getElementById('bal').innerText = r.data.balance;
          }catch(e){ document.getElementById('bal').innerText = '-'; }
        }

        document.getElementById('place').addEventListener('click', async ()=>{
          const user = document.getElementById('user').value || 'guest';
          const side = document.getElementById('side').value;
          const price = parseFloat(document.getElementById('price').value);
          const amount = parseFloat(document.getElementById('amount').value);
          if(!price || !amount){ alert('enter price & amount'); return; }
          try{
            const r = await api.post('/order', { user, side, price, amount });
            if(r.data.error) alert(r.data.error);
            await refreshBook(); await refreshTrades(); await refreshBal(user);
          }catch(e){ alert('error placing order'); console.error(e); }
        });

        document.getElementById('faucet').addEventListener('click', async ()=>{
          const user = document.getElementById('user').value || 'alice';
          await api.post('/deposit', { user, amount: 100 });
          await refreshBal(user);
        });

        document.getElementById('depBtn').addEventListener('click', async ()=>{
          const user = document.getElementById('depUser').value;
          const amount = Number(document.getElementById('depAmt').value);
          if(!user || !amount) return alert('enter user and amount');
          await api.post('/deposit', { user, amount });
          await refreshBal(user);
        });

        document.getElementById('wdBtn').addEventListener('click', async ()=>{
          const user = document.getElementById('wdUser').value;
          const amount = Number(document.getElementById('wdAmt').value);
          if(!user || !amount) return alert('enter user and amount');
          try{
            const r = await api.post('/withdraw', { user, amount });
            if(r.data.error) alert(r.data.error);
            await refreshBal(user);
          }catch(e){ alert('withdraw error'); console.error(e); }
        });

        // auto refresh every 2s
        setInterval(()=>{ refreshBook(); refreshTrades(); const u = document.getElementById('user').value || 'alice'; refreshBal(u); }, 2000);
        // initial
        refreshBook(); refreshTrades(); refreshBal('alice');
      </script>
    </body>
  </html>`);
});

// -------------------------
// Start server
// -------------------------
const PORT = process.env.PORT || 5000;
app.listen(PORT, ()=> console.log('Hostage dev server running at http://localhost:' + PORT));# Hostage
Hostage
