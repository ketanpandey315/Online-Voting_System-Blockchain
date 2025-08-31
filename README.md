# 🗳️ Online Voting System Using Blockchain

> A secure, transparent, and decentralized **e-voting system** built using **Blockchain (Ethereum + Solidity)** that ensures fairness, eliminates fraud, and promotes digital democracy.  

![Blockchain](https://img.shields.io/badge/Blockchain-Ethereum-blue?style=flat-square&logo=ethereum)
![Solidity](https://img.shields.io/badge/SmartContracts-Solidity-black?style=flat-square&logo=solidity)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Status](https://img.shields.io/badge/Status-Active-success?style=flat-square)

---

## 🚀 Introduction
In any democracy, voting is a **fundamental right** that enables citizens to choose their leaders. However, traditional voting systems face challenges like **fraud, inefficiency, and low voter turnout**.  

This project introduces a **Blockchain-based Online Voting System** that ensures:
- ✅ Secure authentication via Aadhaar ID  
- ✅ One person, one vote (immutability)  
- ✅ Transparency with anonymity  
- ✅ Decentralized, tamper-proof storage  

---

## ✨ Features
- 🔐 **User Authentication** – Voter registration with Aadhaar, email, and mobile verification.  
- 🗳️ **One-Time Voting** – Each user can cast a vote only once per election.  
- 👨‍💼 **Admin Dashboard** – Manage candidates, create elections, and view statistics.  
- 📊 **Real-time Results** – Transparent and instant counting of votes.  
- 🌐 **Decentralized Storage** – Votes stored securely on the Ethereum blockchain.  
- 📱 **Responsive UI** – User-friendly interface for both voters and admins.  

---

## 🛠️ Tech Stack
**Frontend:**  
- HTML5, CSS3, JavaScript  
- React.js (for interactive UI)  

**Backend & Blockchain:**  
- Node.js  
- Solidity (Smart Contracts)  
- Ethereum (Ganache / Truffle / Web3.js)  

**Database (if used):**  
- MongoDB / MySQL (for metadata)  

**Tools:**  
- Metamask (Wallet)  
- Remix IDE / Truffle Suite  
- Ganache (Local Ethereum Network)  

---

## 🧩 System Modules
### 👨‍💼 Admin
- Dashboard with election statistics  
- Add candidates  
- Create/update elections  
- Manage candidate details  

### 👤 User (Voter)
- Sign up / Login  
- Voter registration  
- Cast vote securely (once per election)  
- View results  


## ⚙️ Installation & Dependencies

Follow these steps to set up the project on your local machine 👇  

bash
### 1️⃣ Clone the repository
``` git clone https://github.com/your-username/online-voting-blockchain.git ```
``` cd online-voting-blockchain ```

### 2️⃣ Install Node.js dependencies
``` npm install ```

### 3️⃣ Install Truffle (for smart contracts)
``` npm install -g truffle ```

### 4️⃣ Install Ganache CLI (local Ethereum blockchain)
``` npm install -g ganache-cli ```

### 5️⃣ Install Web3.js (Ethereum JS API)
```npm install web3 ```

### 6️⃣ (Optional) For React frontend
``` npm install react react-dom ```