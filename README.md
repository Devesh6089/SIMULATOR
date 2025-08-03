from flask import Flask, request, render_template, redirect, url_for, jsonify
import json
import time
from hashlib import sha256
from uuid import uuid4
from collections import defaultdict

app = Flask(__name__)

# ------------------------
# Blockchain Components
# ------------------------
class Block:
    def __init__(self, index, timestamp, transactions, previous_hash, nonce=0):
        self.index = index
        self.timestamp = timestamp
        self.transactions = transactions
        self.previous_hash = previous_hash
        self.nonce = nonce
        self.hash = self.compute_hash()

    def compute_hash(self):
        block_string = json.dumps(self.__dict__, sort_keys=True)
        return sha256(block_string.encode()).hexdigest()

class Blockchain:
    def __init__(self):
        self.chain = []
        self.current_transactions = []
        self.difficulty = 3
        self.balances = defaultdict(float)
        self.create_genesis_block()

    def create_genesis_block(self):
        genesis_block = Block(0, time.time(), [], "0")
        self.chain.append(genesis_block)

    def get_last_block(self):
        return self.chain[-1]

    def add_transaction(self, sender, recipient, amount):
        amount = float(amount)
        if sender != "MINER" and self.balances[sender] < amount:
            return False
        self.current_transactions.append({
            'sender': sender,
            'recipient': recipient,
            'amount': amount,
            'timestamp': time.time()
        })
        if sender != "MINER":
            self.balances[sender] -= amount
        self.balances[recipient] += amount
        return True

    def proof_of_work(self, block):
        block.nonce = 0
        block.hash = block.compute_hash()
        while not block.hash.startswith('0' * self.difficulty):
            block.nonce += 1
            block.hash = block.compute_hash()
        return block.hash

    def mine_block(self, miner):
        if not self.current_transactions:
            return None
        self.add_transaction("MINER", miner, 10.0)
        last_block = self.get_last_block()
        new_block = Block(index=last_block.index + 1,
                          timestamp=time.time(),
                          transactions=self.current_transactions[:],
                          previous_hash=last_block.hash)
        new_block.hash = self.proof_of_work(new_block)
        self.chain.append(new_block)
        self.current_transactions = []
        return new_block

    def to_dict(self):
        return [block.__dict__ for block in self.chain]

    def get_transaction_history(self):
        history = []
        for block in self.chain:
            for txn in block.transactions:
                txn_copy = txn.copy()
                txn_copy['block'] = block.index
                history.append(txn_copy)
        return history

# ------------------------
# App Initialization
# ------------------------
blockchain = Blockchain()
blockchain.balances['alice'] = 50
blockchain.balances['bob'] = 30
blockchain.balances['carol'] = 20
node_id = str(uuid4()).replace('-', '')

# ------------------------
# Flask Routes
# ------------------------
@app.route('/')
def index():
    return render_template('index.html', balances=blockchain.balances)

@app.route('/send', methods=['POST'])
def send():
    sender = request.form['sender']
    recipient = request.form['recipient']
    amount = request.form['amount']
    success = blockchain.add_transaction(sender, recipient, amount)
    if not success:
        return "Insufficient funds!", 400
    return redirect(url_for('index'))

@app.route('/mine', methods=['POST'])
def mine():
    miner = request.form['miner']
    new_block = blockchain.mine_block(miner)
    if not new_block:
        return "Nothing to mine!"
    return redirect(url_for('index'))

@app.route('/chain')
def get_chain():
    return jsonify(blockchain.to_dict())

@app.route('/balances')
def get_balances():
    return jsonify(blockchain.balances)

@app.route('/transactions')
def get_transactions():
    return jsonify(blockchain.get_transaction_history())

@app.route('/api/send', methods=['POST'])
def api_send():
    data = request.get_json()
    if not all(k in data for k in ('sender', 'recipient', 'amount')):
        return jsonify({"error": "Missing fields"}), 400
    success = blockchain.add_transaction(data['sender'], data['recipient'], data['amount'])
    if not success:
        return jsonify({"error": "Insufficient balance"}), 400
    return jsonify({"message": "Transaction added"}), 201

@app.route('/api/mine', methods=['POST'])
def api_mine():
    data = request.get_json()
    if 'miner' not in data:
        return jsonify({"error": "Miner address required"}), 400
    block = blockchain.mine_block(data['miner'])
    if not block:
        return jsonify({"error": "No transactions to mine"}), 400
    return jsonify(block.__dict__), 201

if __name__ == '__main__':
    app.run(debug=True)


    <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CryptoSim Dashboard</title>
  <link rel="stylesheet" href="/static/style.css" />
  <script defer src="/static/script.js"></script>
</head>
<body>
  <div class="navbar">
    <h1>CryptoSim</h1>
    <ul class="nav-tabs">
      <li class="tab-link active" data-tab="send">Send</li>
      <li class="tab-link" data-tab="mine">Mine</li>
      <li class="tab-link" data-tab="balances">Balances</li>
      <li class="tab-link" data-tab="explorer">Explorer</li>
      <li class="tab-link" data-tab="history">History</li>
    </ul>
  </div>

  <div class="tab-content">
    <div id="send" class="tab-pane active">
      <h2>Send Cryptocurrency</h2>
      <form action="/send" method="POST">
        <input type="text" name="sender" placeholder="Sender Address" required />
        <input type="text" name="recipient" placeholder="Recipient Address" required />
        <input type="number" name="amount" placeholder="Amount" step="0.01" required />
        <button type="submit">Send</button>
      </form>
    </div>

    <div id="mine" class="tab-pane">
      <h2>Mine a Block</h2>
      <form action="/mine" method="POST">
        <input type="text" name="miner" placeholder="Miner Address" required />
        <button type="submit">Mine Block</button>
      </form>
    </div>

    <div id="balances" class="tab-pane">
      <h2>Balances</h2>
      <div id="balanceList">Loading balances...</div>
    </div>

    <div id="explorer" class="tab-pane">
      <h2>Blockchain Explorer</h2>
      <div id="blockchainView">Loading blockchain...</div>
    </div>

    <div id="history" class="tab-pane">
      <h2>Transaction History</h2>
      <div id="transactionList">Loading transactions...</div>
    </div>
  </div>

  <footer>
    <p>CryptoSim © 2025 | Simulated Blockchain Environment</p>
  </footer>
</body>
</html>


body {
  margin: 0;
  padding: 0;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: linear-gradient(to right, #1f1c2c, #928dab);
  color: #fff;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.navbar {
  background-color: rgba(0, 0, 0, 0.7);
  padding: 20px;
  text-align: center;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.3);
}

.navbar h1 {
  margin: 0;
  font-size: 2.2em;
  color: #f1f1f1;
}

.nav-tabs {
  list-style: none;
  padding: 0;
  display: flex;
  justify-content: center;
  margin-top: 15px;
  gap: 20px;
}

.nav-tabs .tab-link {
  cursor: pointer;
  padding: 10px 20px;
  border-radius: 5px;
  background: #333;
  transition: background 0.3s ease;
}

.nav-tabs .tab-link:hover,
.nav-tabs .tab-link.active {
  background: #0f9d58;
}

.tab-content {
  flex-grow: 1;
  padding: 30px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 30px;
}

.tab-pane {
  display: none;
  max-width: 700px;
  width: 100%;
  background: rgba(255, 255, 255, 0.05);
  padding: 25px;
  border-radius: 10px;
  box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
}

.tab-pane.active {
  display: block;
  animation: fadeIn 0.5s ease-in;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

input, button {
  width: 100%;
  padding: 12px;
  margin: 10px 0;
  border: none;
  border-radius: 5px;
  font-size: 1em;
}

input {
  background: rgba(255, 255, 255, 0.1);
  color: #fff;
}

button {
  background: #0f9d58;
  color: #fff;
  cursor: pointer;
  transition: background 0.3s;
}

button:hover {
  background: #0c7a43;
}

#balanceList, #blockchainView, #transactionList {
  width: 100%;
  overflow-x: auto;
  white-space: pre-wrap;
  background: rgba(0, 0, 0, 0.2);
  padding: 15px;
  border-radius: 5px;
  font-size: 0.9em;
}

footer {
  padding: 20px;
  text-align: center;
  background: #111;
  color: #aaa;
  font-size: 0.85em;
}

@media screen and (max-width: 768px) {
  .nav-tabs {
    flex-direction: column;
    align-items: center;
  }

  .tab-content {
    padding: 15px;
  }

  input, button {
    font-size: 0.95em;
  }
}
