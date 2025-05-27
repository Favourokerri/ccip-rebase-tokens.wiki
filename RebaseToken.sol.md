[Git Source](https://commingsoon)

Inherits: [ISharesRegistry](https://gitlinkwillbehere), Ownable2Step

Author: Favour Okerri.

handels minting of rebase token including setting up of interest in the system

# State Variables
## s_interestRate
This is interest rate that is given to users when they deposit to the vault. it decreases with time.
```solidity
uint256 private s_interestRate = 5e10;
```

## s_userIntrestRate
a mapping that associates a users account to their interest rate
```solidity
 mapping(address user => uint256 intrestRate) private s_userIntrestRate;
```

## s_userLastUpdateTimestamp
this mapping keeps track of the last time a users accrued interest was minted to them 
```solidity
  mapping(address user => uint256 timeStamp) private s_userLastUpdateTimestamp;
```

# Functions
## constructor
The constructor just initializes the token using the ERC20 library from openzepplin
```solidity
constructor() ERC20("Fun Rebase Token", "FRT") {}
```
