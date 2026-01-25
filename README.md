 from web3 import Web3
import time 
 
# --- COMMIT 2: CONNECTION ---   
RPC_URL = "https://mainnet.base.org" # Or Infura/Alchemy URL           
web3 = Web3(Web3.HTTPProvider(RPC_URL))             
MY_ADDRESS = "0xYourWalletAddress"  
        
# --- COMMIT 3 & 4: WATCHER LOGIC ---           
def watch_wallet():      
    last_checked_block = web3.eth.block_numberb      
    print(f"Monitoring started at block {last_checked_block}")             
        
    while True:  
        current_block = web3.eth.get_block("latest", full_transactions=True) 
          
        if current_block.number > last_checked_block:
            print(f"Checking block {current_block.number}...")  
            
            for tx in current_block.transactions: 
                if tx['to'] == MY_ADDRESS or tx['from'] == MY_ADDRESS:
                    print(f"🚨 ALERT: Transaction found! Hash: {tx.hash.hex()}") 
            
            last_checked_block = current_block.number 
        
        time.sleep(10) # Wait for next block
