Welcome to the alpha wiki!

The goal of this project is to demonstrate LSTM-based agents capable of solving a very simple Boolean reasoning task either independently or in cooperation with each other. The primary objective is to build a very simple LSTM-based agent with a sense of its own state of knowledge.

1. If an agent knows the answer to a question (the problem I'm solving here, propositional syllogisms, is laughably simple!) it just provides that answer.
2. If an agent does not know the answer to a question, it asks for help, causing a second agent in the environment to dump its knowledge state.
3. The first agent attempts to use the additional knowledge from the second to solve the problem.

What we are seeking is this:

1. An agent should know enough about its knowledge state to whether whether to answer a question or ask for help.
2. An agent should also know how to dump its knowledge state.
3. An agent should have the ability to recognize propositional sentences as distinct units of knowledge.

A description of key results can be found in the companion story at https://medium.com/@ryan20083437/simple-reasoning-and-knowledge-states-in-a-lstm-based-agent-4e603780cc08 which describes the results in greater detail.  The author will be updating this Wiki with more details.