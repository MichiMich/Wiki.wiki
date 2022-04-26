# installation

# testing
## fuzz testing / fuzzing
foundry can simply do fuzz tests like this (in the .t.sol file):
`function testFuzzing(uint256 _value) public {
bool success = contractxy.function(_value);
assert(success)
`
foundry then will run the test and fuzzing by running `forge test` -> testFuzzing will be running 256 times with different values.