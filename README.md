# Chainlink-Price-Feed-Oracle-
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@chainlink/contracts/src/v0.8/interfaces/AggregatorV3Interface.sol";
import "@openzeppelin/contracts/token/ERC20/ERC20.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

contract OracleRebaseToken is ERC20, Ownable {
    AggregatorV3Interface public priceFeed; // e.g., ETH/USD on Base
    uint256 public lastRebaseTime;
    uint256 public rebaseInterval = 1 days;

    event Rebased(uint256 newSupply);

    constructor(address _priceFeed, address initialOwner) ERC20("RebaseToken", "RBT") Ownable(initialOwner) {
        priceFeed = AggregatorV3Interface(_priceFeed);
        _mint(initialOwner, 1_000_000 * 10 ** decimals());
        lastRebaseTime = block.timestamp;
    }

    function rebase() external {
        require(block.timestamp >= lastRebaseTime + rebaseInterval, "Too early");
        (, int256 price,,,) = priceFeed.latestRoundData();
        require(price > 0, "Invalid price");

        uint256 currentSupply = totalSupply();
        uint256 targetSupply = currentSupply * uint256(price) / 1e8; // simplified logic
        if (targetSupply > currentSupply) {
            _mint(owner(), targetSupply - currentSupply);
        } else if (targetSupply < currentSupply) {
            // burn logic
        }
        lastRebaseTime = block.timestamp;
        emit Rebased(totalSupply());
    }
}
