1. values added: 20
2. final result: 20
3. ar is often not used so that it does not leak outside the intended scope of access. It can potentially pollute the function or global scope. So even though it was made in the if section, it is being used outside of it. 
4. values added: 20
5. It returns an error because the variable is 'let' so it does not exist in line 13 because it was made in the if block. 
6. values added: 0; This case would return a 0 because it is a const so the value does not change after being made, so it was assigned 0 from the start so it would remain that way.
7. It woud return an error because it has the same scope of a let keyword, meaning it can not be accessed outside the block it was made in. It was made in an if block and line 13 it outside that scope. 