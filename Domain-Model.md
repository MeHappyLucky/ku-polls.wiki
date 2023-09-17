![image](https://github.com/MeHappyLucky/ku-polls/assets/114503839/51fba084-1385-4d12-9683-4a7718797435)

## Components
1. **Vote**: This represents an individual vote cast by a user. Each vote is associated with a specific choice and, by extension, a specific question.
2. **User**: Represents individuals who interact with the voting system. Users have the capability to cast votes.
3. **Choice**: Represents the available options or selections that users can choose from when casting their votes. Each choice is tied to a particular question.
4. **Question**: Represents the question or topic for which users are voting. It serves as the context for the choices and votes. Each question can have multiple associated choices.

## Relationships
* A **User** can cast **Vote**. Each vote is linked to a specific user, indicating who cast the vote.
* A **Vote** is associated with a single **Choice**, representing the user's selection among the available options.
* A **Choice** is part of a **Question**, meaning it's one of the options presented to users when they vote on a particular question.
* A **Question** serves as the overarching topic or query for which users are voting. It can have multiple Choices, allowing users to choose from various options when answering the question.