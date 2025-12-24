# 📊 Token Trading dApp - Complete Technical Analysis

> **Project Name:** CoinLocator (Token Trading & Promotion dApp)  
> **Version:** 1.0.3  
> **License:** Limited License - CoinProperty (Dubai, UAE)  
> **Last Analyzed:** December 24, 2024

---

## 📋 Table of Contents

1. [Executive Summary](#executive-summary)
2. [Project Architecture Overview](#project-architecture-overview)
3. [Technology Stack](#technology-stack)
4. [Directory Structure](#directory-structure)
5. [Backend System (app/)](#backend-system)
6. [Frontend System (src/)](#frontend-system)
7. [Blockchain Integration](#blockchain-integration)
8. [Database Architecture](#database-architecture)
9. [API Routes & Endpoints](#api-routes--endpoints)
10. [User Workflows](#user-workflows)
11. [Bot Trading Systems](#bot-trading-systems)
12. [Security Considerations](#security-considerations)
13. [Configuration Files](#configuration-files)
14. [Running the Application](#running-the-application)

---

## 🎯 Executive Summary

**CoinLocator** is a sophisticated Web3 decentralized application (dApp) that combines:

1. **Coin Promotion Platform** - Users can list, vote, and promote cryptocurrency tokens
2. **Trading Bot System** - Automated mempool scanning with frontrunning and sniping capabilities
3. **Tier-Based Rewards** - Gamified engagement with Emerald, Ruby, and Diamond tiers
4. **Treasury Management** - Buy-back treasury with real-time BNB/USD tracking

The platform integrates **React frontend** with a **Node.js/Express backend**, connecting to **Ethereum/BSC blockchains** via Web3 and interacting with **Uniswap V2/V3 DEX routers**.

---

## 🏗️ Project Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        USER BROWSER                              │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                    React Frontend                            │ │
│  │  • Pages (Home, Details, Tiers, Treasury, etc.)             │ │
│  │  • Components (NavBar, PromotedCoins, Filter, etc.)         │ │
│  │  • Context API (Wallet State Management)                     │ │
│  └─────────────────────────────────────────────────────────────┘ │
└──────────────────────────┬──────────────────────────────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        ▼                  ▼                  ▼
┌───────────────┐  ┌───────────────┐  ┌───────────────┐
│   MetaMask    │  │   Firebase    │  │  Express API  │
│   (Wallet)    │  │  (Realtime    │  │   (Backend)   │
│               │  │   Database)   │  │   Port 8080   │
└───────┬───────┘  └───────────────┘  └───────┬───────┘
        │                                      │
        ▼                                      ▼
┌───────────────────────────────────────────────────────────────┐
│                     BLOCKCHAIN LAYER                           │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐ │
│  │ Ethereum    │  │    BSC      │  │  DEX Routers            │ │
│  │ Mainnet     │  │  Network    │  │  • Uniswap V2           │ │
│  │             │  │             │  │  • Uniswap V3           │ │
│  │             │  │             │  │  • Universal Router     │ │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘ │
└───────────────────────────────────────────────────────────────┘
```

---

## 🛠️ Technology Stack

### Frontend
| Technology | Version | Purpose |
|------------|---------|---------|
| React | 17.0.2 | UI Framework |
| React Router DOM | 6.0.0 | Client-side routing |
| Material-UI | 4.12.4 / 5.10.9 | UI Components |
| SASS | 1.43.4 | CSS Preprocessing |
| Axios | 0.21.4 | HTTP Requests |
| Ethers.js | 5.4.6 | Blockchain interaction |
| Web3.js | 1.6.0 | Blockchain interaction |
| Firebase | 8.3.1 | Realtime Database |
| MUI DataTables | 3.8.2 | Data display |

### Backend
| Technology | Version | Purpose |
|------------|---------|---------|
| Node.js | ≥18.19.0 | Runtime |
| Express | - | Web framework |
| Sequelize | 5.16.0 | ORM |
| SQLite3 | 5.1.6 | Local database |
| Body-Parser | 1.19.0 | Request parsing |
| CORS | 2.8.5 | Cross-origin requests |

### Blockchain
| Technology | Purpose |
|------------|---------|
| @metamask/detect-provider | Wallet detection |
| @web3-react/core | React Web3 hooks |
| @truffle/hdwallet-provider | HD Wallet support |
| @openzeppelin/contracts | Smart contract standards |

---

## 📁 Directory Structure

```
tokentradingdapp-main/
│
├── 📂 app/                          # BACKEND SERVER
│   ├── 📂 config/
│   │   └── database.js              # SQLite configuration
│   ├── 📂 constant/
│   │   ├── erc20.js                 # ERC20 ABI & Router addresses
│   │   ├── uniswapV3RouterABI.json  # Uniswap V3 contract ABI
│   │   └── Weth.json                # WETH contract ABI
│   ├── 📂 controllers/
│   │   ├── botController.js         # Bot start/stop operations
│   │   ├── frontController.js       # Frontrunning bot logic (814 lines)
│   │   ├── settingController.js     # Settings management
│   │   ├── snippingController.js    # Sniping bot logic (288 lines)
│   │   ├── tokenController.js       # Token CRUD operations
│   │   └── transactionController.js # Transaction handling
│   ├── 📂 models/
│   │   ├── Front.js                 # Frontrunning settings model
│   │   ├── FrontDetail.js           # Frontrunning transaction logs
│   │   ├── Snipping.js              # Sniping settings model
│   │   ├── SnippingDetail.js        # Sniping transaction logs
│   │   ├── Token.js                 # Token watchlist model
│   │   └── index.js                 # Model exports & Sequelize init
│   ├── 📂 routes/
│   │   ├── bots.js                  # Bot control endpoints
│   │   ├── setting.js               # Settings endpoints
│   │   ├── token.js                 # Token management endpoints
│   │   └── transactions.js          # Transaction endpoints
│   ├── 📂 test/                     # Test files & libraries
│   └── index.js                     # Express server entry point
│
├── 📂 src/                          # FRONTEND APPLICATION
│   ├── 📂 assets/
│   │   ├── 📂 fonts/                # Custom fonts (digital-7)
│   │   └── 📂 img/                  # Images (banners, icons, tiers)
│   ├── 📂 components/
│   │   ├── BuyCard/                 # Purchase card component
│   │   ├── DetailInfo/              # Token detail information
│   │   ├── DetailMarket/            # Market data display
│   │   ├── Filter/                  # Coin filtering options
│   │   ├── Footer/                  # Page footer
│   │   ├── Intro/                   # Introduction section
│   │   ├── NavBar/                  # Navigation bar (188 lines)
│   │   ├── Overview/                # Dashboard overview
│   │   ├── PromotedCoins/           # Promoted coins table (681 lines)
│   │   ├── TierCard/                # Tier display cards
│   │   └── TrendBar/                # Trending coins bar
│   ├── 📂 helpers/
│   │   ├── 📂 abis/                 # Smart contract ABIs
│   │   ├── 📂 configurations/       # Environment configs
│   │   ├── contract.js              # Contract initialization
│   │   ├── firebase.js              # Firebase configuration
│   │   ├── interact.js              # Smart contract interactions
│   │   ├── timer.js                 # Timer utilities
│   │   └── wallet.js                # Wallet connection logic
│   ├── 📂 pages/
│   │   ├── Buy/                     # Token purchase page
│   │   ├── Default/                 # Home/landing page
│   │   ├── Details/                 # Token details page
│   │   ├── Home/                    # Main home wrapper
│   │   ├── Levelup/                 # Tier upgrade page
│   │   ├── Listcoin/                # List new coin form
│   │   ├── Mainpage/                # Main routing container
│   │   ├── PromotePage/             # Promotion management
│   │   ├── Tiers/                   # Tier information page
│   │   └── Treasury/                # Treasury status page
│   ├── App.js                       # Root React component
│   ├── App.scss                     # Global styles
│   ├── context.js                   # React Context (state mgmt)
│   └── index.js                     # React DOM entry point
│
├── 📂 public/
│   ├── icon.png                     # Favicon
│   ├── index.html                   # HTML template
│   └── manifest.json                # PWA manifest
│
├── .env                             # Environment variables
├── package.json                     # Dependencies & scripts
├── check-environment.js             # Node version checker
└── README.md                        # Project documentation
```

---

## ⚙️ Backend System

### Entry Point: `app/index.js`

The Express server initializes on **port 8080** and handles:

```javascript
// Server configuration
var port = process.env.PORT || 8080;

// Middleware
app.use(bodyParser.json());
app.use(cors());

// Routes registration
app.use('/setting', settingRoute);
app.use('/bots', botRoute);
app.use('/transactions', transactionRoute);
app.use('/tokens', tokenRoute);

// Auto-shutdown after 5 minutes (300000ms)
setTimeout(() => { exitApp(); }, 300000);

// Global WebSocket clients management
global.wsClients = {};
global.snipSubscription = null;
global.frontSubscription = null;
```

### Controllers

#### 1. **botController.js** - Bot Operations Manager

Controls the start/stop of trading bots:

| Function | Description |
|----------|-------------|
| `startSnipping(req, res)` | Starts liquidity sniping bot |
| `stopSnipping(req, res)` | Stops sniping and unsubscribes from mempool |
| `getSnippingStatus(req, res)` | Returns current sniping configuration |
| `startFront(req, res)` | Starts frontrunning bot |
| `stopFront(req, res)` | Stops frontrunning bot |
| `getFrontStatus(req, res)` | Returns frontrunning configuration |

**Sniping Bot Parameters:**
```javascript
{
  node: "wss://...",     // WebSocket RPC endpoint
  wallet: "0x...",       // Target wallet address
  key: "private_key",    // Wallet private key
  token: "0x...",        // Token to snipe
  amount: "0.1",         // ETH/BNB amount
  slippage: "10",        // Slippage tolerance %
  gasprice: "5",         // Gas price in Gwei
  gaslimit: "400000"     // Gas limit
}
```

**Frontrunning Bot Parameters:**
```javascript
{
  node: "wss://...",     // WebSocket RPC endpoint
  wallet: "0x...",       // Your wallet address
  key: "private_key",    // Wallet private key  
  amount: "0.1",         // Base trade amount
  percent: "50",         // Percentage of target trade
  minbnb: "0.1",         // Minimum BNB to copy
  maxbnb: "10"           // Maximum BNB to copy
}
```

---

#### 2. **frontController.js** - Frontrunning Engine (814 lines)

The core trading bot that monitors the mempool for profitable transactions.

**Key Functions:**

| Function | Lines | Purpose |
|----------|-------|---------|
| `scanMempool()` | 35-177 | Main mempool scanning loop |
| `parseTx()` | 179-387 | Decode transaction data |
| `handleTransaction()` | 389-409 | Validate & filter transactions |
| `buy()` | 493-590 | Execute buy on Uniswap V2 |
| `buyOnV3()` | 415-491 | Execute buy on Uniswap V3 |
| `sell()` | 622-716 | Execute sell on Uniswap V2 |
| `sellOnV3()` | 718-814 | Execute sell on Uniswap V3 |

**Supported DEX Methods:**

```javascript
buy_method[0] = '0x7ff36ab5';  // swapExactETHForTokens
buy_method[1] = '0xb6f9de95';  // swapExactETHForTokensSupportingFeeOnTransferTokens
buy_method[2] = '0xfb3bdb41';  // swapETHForExactTokens
buy_method[3] = '0x18cbafe5';  // swapExactTokensForEth
buy_method[4] = '0x8803dbee';  // swapTokensForExactEth
buy_method[5] = '0xac9650d8';  // Multicall (Uniswap V3)
buy_method[6] = '0x414bf389';  // exactInputSingle (Uniswap V3)
buy_method[7] = '0x3593564c';  // Execute (Universal Router)
```

**Mempool Scanning Flow:**

```
1. Connect to WebSocket node
2. Subscribe to 'pendingTransactions'
3. For each transaction:
   ├── Check if from watched wallet
   ├── Parse transaction input data
   ├── Identify swap method (buy/sell)
   ├── Extract token address & amount
   ├── If BUY and within min/max range:
   │   └── Execute frontrun buy with higher gas
   └── If SELL detected:
       └── Execute copy-sell
4. Log all transactions to database
5. Notify WebSocket clients of updates
```

---

#### 3. **snippingController.js** - Liquidity Sniping (288 lines)

Detects new liquidity additions and buys immediately.

**Detected Liquidity Events:**
```javascript
txFunc == '0xf305d719'  // addLiquidityETH
txFunc == '0xe8e33700'  // addLiquidity
txFunc == '0x0d295980'  // openTrading
txFunc == '0xc9567bf9'  // openTrading (alternate)
txFunc == '0xe8078d94'  // launch
```

**Sniping Flow:**
```
1. Monitor mempool for pending transactions
2. Detect addLiquidity/openTrading calls
3. Match token address with target
4. Wait for liquidity transaction confirmation
5. Execute immediate buy via PancakeSwap V2
6. Log detection and buy transactions
7. Broadcast updates to WebSocket clients
```

---

### Models (Sequelize ORM)

#### Front.js - Frontrunning Configuration
```javascript
{
  status: STRING,    // "0" or "1" (running)
  node: STRING,      // WebSocket RPC URL
  wallet: STRING,    // Wallet address
  key: STRING,       // Private key (encrypted)
  amount: STRING,    // Trade amount
  percent: STRING,   // Copy percentage
  minbnb: STRING,    // Minimum trigger
  maxbnb: STRING     // Maximum trigger
}
```

#### Token.js - Watched Wallets/Tokens
```javascript
{
  name: STRING,      // Token name
  symbol: STRING,    // Token symbol
  address: STRING,   // Contract address
  actions: STRING    // Actions to take
}
```

#### FrontDetail.js / SnippingDetail.js - Transaction Logs
```javascript
{
  timestamp: DATE,
  token: STRING,
  action: STRING,    // "Detect", "Buy", "Sell"
  price: FLOAT,
  transaction: STRING // TX hash
}
```

---

## 🎨 Frontend System

### Application Entry Point

**`src/index.js`**
```javascript
ReactDOM.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>,
  document.getElementById('root')
);
```

**`src/App.js`**
```javascript
function App() {
  return (
    <div className="App">
      <Home />
      <NotificationContainer />
    </div>
  );
}
```

### Context API - Global State Management

**`src/context.js`**

Manages application-wide state:

```javascript
export const AppContext = createContext({
  walletAddress,          // Connected wallet address
  voteCountChanged,       // Vote update trigger
  synchroTables,          // Table sync trigger
  adminFlag,              // Admin mode flag
  handleWalletAddress(),
  handleVoteCountChanged(),
  handleSynchroTables(),
  handleAdminFlag(),
});
```

### Routing Structure

**`src/pages/Mainpage/Mainpage.js`**

```javascript
<WalletProvider>
  <BrowserRouter>
    <NavBar />
    <Routes>
      <Route path="/" element={<Default />} />
      <Route path="/listcoin" element={<Listcoin />} />
      <Route path="/tiers" element={<Tiers />} />
      <Route path="/details/:id" element={<Details />} />
      <Route path="/levelup" element={<Levelup />} />
      <Route path="/treasury" element={<Treasury />} />
      <Route path="/promote" element={<PromotePage />} />
    </Routes>
  </BrowserRouter>
</WalletProvider>
```

### Pages Overview

| Page | Path | Description |
|------|------|-------------|
| **Default** | `/` | Homepage with banners, promoted coins, filters |
| **Listcoin** | `/listcoin` | Form to submit new tokens |
| **Tiers** | `/tiers` | Tier system explanation |
| **Details** | `/details/:id` | Individual token information |
| **Levelup** | `/levelup` | Upgrade token tier |
| **Treasury** | `/treasury` | Treasury balance & vote tracker |
| **PromotePage** | `/promote` | Token promotion options |

---

### Key Components

#### 1. **NavBar** (188 lines)

Navigation with wallet connection:

```javascript
// Wallet states
const [isMetaMaskInstalled, setIsMetaMaskInstalled] = useState(false);
const { walletAddress, handleWalletAddress } = useContext(AppContext);

// Wallet listeners
window.ethereum.on("accountsChanged", (accounts) => { ... });
window.ethereum.on("chainChanged", () => { ... });

// Navigation buttons
- Logo → "/"
- List Coin → "/listcoin"
- Promote → "/promote"
- Connect/Disconnect Wallet
- Buy Back Treasury → "/treasury"
- Lottery, Staking, Level Up buttons
```

#### 2. **PromotedCoins** (681 lines)

Data table showing promoted tokens with:

- **Firebase Integration**: Reads from `/coinlist`
- **CoinMarketCap API**: Fetches live prices
- **Voting System**: Vote with ETH payment
- **Watchlist**: Add/remove favorites
- **Tier Display**: Emerald < Ruby < Diamond

**Table Columns:**
```
Logo | Name | Chain | MCAP | Change 24h | Launch | Tier | Vote Count | Vote Button | Watchlist
```

**Tier Thresholds:**
```javascript
if (voteCount >= ENVS.DIAMOND_TIRE_LIMIT) tier = Diamond
else if (voteCount >= ENVS.RUBY_TIRE_LIMIT) tier = Ruby
else tier = Emerald
```

**Voting Logic:**
```javascript
voteClicked = async (id) => {
  // 1. Check daily vote limit (5 per day)
  // 2. Send ETH to charity address
  // 3. Update Firebase vote counts
  // 4. Send Telegram notification if tier reached
}
```

### Helpers

#### `wallet.js` - MetaMask Integration

```javascript
connectWallet = async () => {
  // 1. Detect Ethereum provider
  // 2. Check chain ID matches config
  // 3. Request account access
  // 4. Switch chain if needed
  // Return: { address, status }
}

getCurrentWalletConnected = async () => {
  // Get currently connected wallet
}
```

#### `interact.js` - Smart Contract Functions

```javascript
buyNitrogem(walletAddress, amount, bnbAmount)    // Buy Nitrogem tokens
buyRubyTier(walletAddress, bnbAmount)            // Purchase Ruby tier
buyDiamondTier(walletAddress, bnbAmount)         // Purchase Diamond tier
voteWithNitrogem(walletAddress, nitroAmount)     // Vote using Nitrogem
```

---

## ⛓️ Blockchain Integration

### Smart Contract Addresses (Ethereum/Goerli)

```javascript
// Uniswap V2 Router
PAN_ROUTER: "0x7a250d5630B4cF539739dF2C5dAcb4c659F2488D"

// Uniswap V3 Router  
PAN_ROUTER3: "0xE592427A0AEce92De3Edee1F18E0157C05861564"

// Universal Router (New)
PAN_ROUTER_UINVERSAL: "0x3fC91A3afd70395Cd496C647d5a6CC9D4B2b7FAD"

// Universal Router (Old)
PAN_ROUTER_UINVERSAL_OLD: "0xEf1c6E67703c7BD7107eed8303Fbe6EC2554BF6B"

// Wrapped ETH (Goerli)
WBNB: "0xB4FBF271143F4FBf7B91A5ded31805e42b2208d6"
```

### ERC20 ABI Functions

```javascript
approve(spender, value)           // Approve spending
totalSupply()                     // Get total supply
transferFrom(from, to, value)     // Transfer tokens
decimals()                        // Get decimal places
balanceOf(owner)                  // Get balance
transfer(to, value)               // Direct transfer
allowance(owner, spender)         // Check allowance
```

### DEX Router Functions

**Uniswap V2:**
```javascript
getAmountsOut(amountIn, path)                    // Quote swap
swapExactETHForTokens(amountOutMin, path, to, deadline)
swapExactTokensForETH(amountIn, amountOutMin, path, to, deadline)
swapExactTokensForETHSupportingFeeOnTransferTokens(...)
```

**Uniswap V3:**
```javascript
exactInputSingle({
  tokenIn, tokenOut, fee, recipient,
  deadline, amountIn, amountOutMinimum, sqrtPriceLimitX96
})
```

---

## 🗄️ Database Architecture

### SQLite (Local - Backend)

**File:** `./server/data/database.sqlite`

**Tables:**
- `Fronts` - Frontrunning bot configuration
- `FrontDetails` - Frontrunning transaction history
- `Snippings` - Sniping bot configuration
- `SnippingDetails` - Sniping transaction history
- `Tokens` - Watched wallets/tokens list

### Firebase Realtime Database (Cloud - Frontend)

**Structure:**
```
/
├── coinlist/
│   └── {coin_id}/
│       ├── name: string
│       ├── symbol: string
│       ├── logo: string (URL)
│       ├── network: string
│       ├── launch: number (epoch)
│       ├── presale: boolean
│       ├── promoted: number
│       ├── voteCount: number
│       ├── dailyCount: number
│       ├── dailyStart: number
│       ├── weeklyCount: number
│       ├── weeklyStart: number
│       └── watchlist: string (comma-separated wallets)
│
└── votelimit/
    └── {limit_id}/
        ├── wallet: string
        ├── dailyStart: number
        └── dailyCount: number
```

---

## 🔌 API Routes & Endpoints

### Bot Control (`/bots`)

| Method | Endpoint | Body | Description |
|--------|----------|------|-------------|
| POST | `/bots/startSnipping` | Sniping config | Start liquidity sniping |
| POST | `/bots/stopSnipping` | - | Stop sniping |
| GET | `/bots/getSnippingStatus` | - | Get current sniping status |
| POST | `/bots/startFront` | Front config | Start frontrunning |
| POST | `/bots/stopFront` | - | Stop frontrunning |
| GET | `/bots/getFrontStatus` | - | Get frontrunning status |

### Token Management (`/tokens`)

| Method | Endpoint | Body | Description |
|--------|----------|------|-------------|
| GET | `/tokens/list` | - | List all watched tokens |
| POST | `/tokens/add` | Token data | Add token to watchlist |
| POST | `/tokens/del` | Token ID | Remove token from watchlist |

---

## 👤 User Workflows

### 1. Connecting Wallet

```
User clicks "Connect Wallet"
       │
       ▼
MetaMask extension detected?
       │
   ┌───┴───┐
   No     Yes
   │       │
   ▼       ▼
Show      Check chain ID
install   matches config
link           │
           ┌───┴───┐
           No     Yes
           │       │
           ▼       ▼
        Switch   Request
        chain    accounts
           │       │
           └───┬───┘
               ▼
        Store wallet in Context
               │
               ▼
        Update UI (show address)
```

### 2. Voting for a Token

```
User clicks VOTE button
       │
       ▼
Check wallet connected
       │
   ┌───┴───┐
   No     Yes
   │       │
   ▼       ▼
Show     Check daily vote limit
error         │
         ┌────┴────┐
         ≥5       <5
         │         │
         ▼         ▼
       Error    Create transaction
                   │
                   ▼
              Send ETH to charity address
                   │
                   ▼
              Update Firebase:
              - voteCount++
              - dailyCount++
              - weeklyCount++
                   │
                   ▼
              Check tier thresholds
                   │
              ┌────┴────┐
              Ruby     Diamond
              │         │
              ▼         ▼
           Send Telegram notification
```

### 3. Frontrunning Bot Operation

```
Admin starts frontrunning bot
       │
       ▼
Connect to WebSocket node
       │
       ▼
Subscribe to pendingTransactions
       │
       ▼
┌──────────────────────────┐
│   For each transaction:   │
│         │                 │
│         ▼                 │
│   Is from watched wallet? │
│    ┌────┴────┐           │
│    No       Yes          │
│    │         │           │
│  Skip     Parse TX data   │
│              │            │
│              ▼            │
│    Is DEX swap method?    │
│    ┌────┴────┐           │
│    No       Yes          │
│    │         │           │
│  Skip    Is BUY or SELL?  │
│         ┌────┴────┐      │
│        BUY      SELL     │
│         │         │      │
│         ▼         ▼      │
│   Amount in range? Copy sell│
│    ┌────┴────┐           │
│    No       Yes          │
│    │         │           │
│  Skip    Execute         │
│         frontrun buy     │
│              │           │
│              ▼           │
│       Log to database    │
│              │           │
│              ▼           │
│    Notify WebSocket      │
│         clients          │
└──────────────────────────┘
```

---

## 🤖 Bot Trading Systems

### Frontrunning Bot

**Purpose:** Copy trades from successful wallets before they execute.

**How it works:**
1. Monitors the mempool for pending transactions
2. Filters transactions from "watched" wallet addresses
3. Decodes swap parameters (token, amount, direction)
4. Executes the same trade with higher gas price
5. Your transaction confirms before the original

**Configuration:**
```javascript
{
  node: "wss://mainnet.infura.io/ws/v3/YOUR_KEY",
  wallet: "0xYourWallet",
  key: "YourPrivateKey",
  amount: "0.1",      // Base trade amount in ETH
  percent: "50",      // Copy 50% of their trade
  minbnb: "0.1",      // Only copy trades ≥ 0.1 ETH
  maxbnb: "5"         // Only copy trades ≤ 5 ETH
}
```

### Sniping Bot

**Purpose:** Buy tokens immediately when liquidity is added.

**How it works:**
1. Monitors mempool for `addLiquidity` transactions
2. Matches target token address
3. Waits for liquidity TX confirmation
4. Executes buy immediately after
5. Gets tokens at initial price before others

**Configuration:**
```javascript
{
  node: "wss://mainnet.infura.io/ws/v3/YOUR_KEY",
  wallet: "0xYourWallet",
  key: "YourPrivateKey",
  token: "0xTargetToken",
  amount: "0.1",          // ETH to spend
  slippage: "10",         // 10% slippage tolerance
  gasprice: "50",         // 50 Gwei
  gaslimit: "400000"
}
```

---

## 🔒 Security Considerations

### Current Implementations

1. **CORS Enabled** - Cross-origin requests allowed
2. **Chain ID Validation** - Verifies correct network
3. **API Key Verification** - External verification system

### Security Warnings

> ⚠️ **CRITICAL SECURITY ISSUES:**

1. **Private Keys in Memory** - Keys are passed as strings
2. **No Input Sanitization** - SQL injection potential
3. **Exposed API Keys** - CoinMarketCap key visible in code
4. **OpenAI Key in .env** - Environment file contains API keys
5. **No Rate Limiting** - API endpoints have no throttling
6. **WebSocket No Auth** - Bot controls have no authentication

### Recommendations

1. Use hardware wallet integration (WalletConnect)
2. Encrypt private keys at rest
3. Implement API authentication
4. Add rate limiting middleware
5. Move API keys to secure vault
6. Add input validation/sanitization

---

## 📝 Configuration Files

### `.env`
```env
SKIP_PREFLIGHT_CHECK=true
OPENAI_KEY=sk-proj-...
OPENAI_MODEL=gpt-4o
```

### `package.json` Scripts
```json
{
  "start": "npm run check-env && npm run app:pre | react-scripts start",
  "prepare": "npm run app:pre | react-scripts build",
  "app:pre": "node app/index.js",
  "check-env": "node ./check-environment.js",
  "test": "react-scripts test"
}
```

### `.nvmrc`
```
v18.19.0
```

### `.prettierrc`
```json
{
  "trailingComma": "es5",
  "tabWidth": 2,
  "semi": false,
  "singleQuote": true,
  "printWidth": 100
}
```

---

## 🚀 Running the Application

### Prerequisites

1. **Node.js** ≥ 18.19.0
2. **npm** ≥ 8.0.0
3. **MetaMask** browser extension
4. **Infura/Alchemy** WebSocket RPC endpoint

### Installation

```bash
# Clone repository
git clone <repository-url>
cd tokentradingdapp-main

# Install dependencies
npm install

# Start application (starts backend + frontend)
npm start
```

### Application Flow

```
npm start
    │
    ├── check-environment.js (verify Node version)
    │
    ├── node app/index.js (start Express on :8080)
    │   └── Auto-shutdown after 5 minutes
    │
    └── react-scripts start (start React on :3000)
        └── Opens http://localhost:3000
```

### Environment Setup

1. Configure `.env` with required API keys
2. Set up Firebase project and update `firebase.js`
3. Configure chain-specific settings in `helpers/configurations/`
4. Add WebSocket RPC URLs for mempool access

---

## 🔗 External Dependencies

| Service | Purpose | Configuration |
|---------|---------|---------------|
| **Infura/Alchemy** | WebSocket RPC | Bot node URL |
| **Firebase** | Realtime database | `firebase.js` |
| **CoinMarketCap** | Price data | API key in code |
| **Telegram** | Notifications | Server URL |
| **Heroku Proxy** | CORS bypass | Hardcoded URL |

---

## 📊 Summary

**CoinLocator** is a full-stack Web3 application combining:

- ✅ React-based coin promotion platform
- ✅ Node.js/Express backend API
- ✅ Firebase realtime database
- ✅ MetaMask wallet integration
- ✅ Uniswap V2/V3 DEX integration
- ✅ Automated trading bots (frontrunning + sniping)
- ✅ Tier-based voting system
- ✅ Treasury management

**Primary Use Cases:**
1. List and promote cryptocurrency tokens
2. Vote for favorite projects
3. Track trending coins
4. Automate DEX trading strategies

---

*Documentation generated by comprehensive code analysis - December 24, 2024*
