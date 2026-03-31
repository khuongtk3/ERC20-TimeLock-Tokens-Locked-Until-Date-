# ERC20-TimeLock-Tokens-Locked-Until-Date-
ERC20 TimeLock (Tokens Locked Until Date)
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/IERC20.sol";

contract TokenLock {
    IERC20 public token;
    uint256 public unlockTime;

    constructor(address _token, uint256 _unlockTime) {
        token = IERC20(_token);
        unlockTime = _unlockTime;
    }

    function release() public {
        require(block.timestamp >= unlockTime, "Locked");
        token.transfer(msg.sender, token.balanceOf(address(this)));
    }
}
