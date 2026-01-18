# 🛡️ Hybrid AI-Blockchain Phishing Defense System
# Please Contact this mail {eshakhil6@gmail.com} for more information

![Build Status](https://img.shields.io/badge/build-passing-brightgreen)
![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![Solidity](https://img.shields.io/badge/Solidity-0.8.0-lightgrey)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.10-orange)
![License](https://img.shields.io/badge/license-MIT-green)

> A decentralized, privacy-preserving cybersecurity framework combining CNN-LSTM Deep Learning for detection and Ethereum Smart Contracts for immutable threat intelligence.


## 📖 Overview

Phishing attacks are evolving faster than traditional blacklists can update. This project introduces a **Hybrid Defense Mechanism** that merges the predictive power of AI with the immutability of Blockchain.

* **The Brain (Off-Chain):** A Hybrid **CNN-LSTM** model analyzes URLs in real-time, extracting spatial features (via CNN) and sequential dependencies (via LSTM) to detect zero-day phishing attacks.
* **The Ledger (On-Chain):** A **Smart Contract** on the Ethereum network acts as a decentralized blacklist. Once a threat is validated, its hash is stored permanently, preventing tampering or censorship.
* **The Shield (Client):** A **Browser Extension** intercepts navigation events, queries the AI/Blockchain controller, and blocks malicious sites instantly.

## 🚀 Key Features

| Feature | Description |
| :--- | :--- |
| **Hybrid AI Engine** | Uses **CNN** for pattern recognition and **LSTM** for sequential analysis, achieving high accuracy on complex URL structures. |
| **Immutable Blacklist** | Phishing records are stored on the Blockchain, ensuring no single entity can alter the threat database. |
| **Privacy Preservation** | User browsing history is never exposed. Only cryptographic hashes (`Keccak256`) of suspected URLs are sent to the chain. |
| **Real-Time Protection** | The browser extension provides sub-second analysis of every visited URL. |
| **Validator Consensus** | Implements a multi-signature validation mechanism to prevent false positives before blacklisting. |

## 🏗️ System Architecture

The system is divided into two primary layers:

1.  **Off-Chain Analysis Layer:**
    * **Component:** Python Flask API + TensorFlow.
    * **Role:** Handles feature extraction (89 statistical features), character embedding, and deep learning inference.
2.  **On-Chain Settlement Layer:**
    * **Component:** Solidity Smart Contract.
    * **Role:** Stores the "State of Truth." If a URL hash exists here, it is blocked globally across all connected clients.

## 🛠️ Tech Stack

* **AI/ML:** Python, TensorFlow, Keras, Scikit-Learn (CNN-LSTM Architecture).
* **Blockchain:** Solidity, Hardhat, Ganache (Local), Sepolia (Testnet).
* **Backend:** Flask, Web3.py.
* **Frontend:** JavaScript (Manifest V3 Chrome Extension).
* **Data:** 11,000+ labeled phishing/legitimate domains (Kaggle Dataset).

## ⚡ Installation & Setup

### Prerequisites
* Node.js & npm
* Python 3.9+
* Ganache (for local blockchain)
* Google Chrome (Developer Mode)

### 1. Blockchain Deployment
```bash
cd blockchain
npm install
npx hardhat compile
# Ensure Ganache is running on port 7545
npx hardhat run deploy.js --network localhost
Copy the deployed Contract Address for the next step.

2. AI & Backend Setup
Bash

cd backend
pip install -r requirements.txt
# Update 'CONTRACT_ADDRESS' in app.py with your deployed address
python app.py
3. Browser Extension
Open Chrome and navigate to chrome://extensions.

Enable Developer Mode (top right).

Click Load Unpacked.

Select the extension folder from this repository.

🧪 Usage
Start the System: Ensure Ganache is running and the Python backend is live.

Browse: Navigate to any website. The extension icon will indicate the status.

Simulate Attack: Visit a known phishing site or force a high risk score in the backend configuration.

Block: A "Red Screen" overlay will prevent access if the site is flagged by the AI or found in the Blockchain ledger.

📚 References & Research
This project implements concepts from the following research papers:

Z. Ullah et al. (2024) - "AI Cyber-Chain: Combining AI and Blockchain" (IEEE Access).

S. Ariyadasa et al. (2020) - "Detecting phishing attacks using combined LSTM and CNN" (Int. J. Advanced Applied Sciences).

F. Trad et al. (2024) - "MLPhishChain: ML-based blockchain framework" (Frontiers in Blockchain).

A. Tolah (2026) - "BlockIntelChain: Blockchain-based cyberthreat intelligence" (Scientific Reports).

📄 License
This project is licensed under the MIT License - see the LICENSE file for details.
