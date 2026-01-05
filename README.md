# base2ss
Tracking Active Contracts Per Block
contracts = set(tx["to"] for tx in block.transactions if tx["to"])
print("Active contracts:", len(contracts))
