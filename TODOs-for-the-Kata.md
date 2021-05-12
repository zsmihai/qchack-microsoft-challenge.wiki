This page is for describing todos for the branch which contains the version to be added to https://github.com/microsoft/QuantumKatas (hopefully). The branch for this is https://github.com/zsmihai/QuantumKatas/tree/qchack-mastermind-color-guessing . The format for the kata is different from what we implemented for QCHack: there is no C# harness, or user input; only tasks and tests in Q#.

TODO List:
When issues from this list are resolved, please mark them as (Done)

- (Done) Implement the file structure required by the kata format: Tasks.qs (with empty blocks which need to be filled), Tests.qs (with tests), ReferenceImplementations.qs (with example implementations for the tasks in Tasks.qs) 
- Consider renaming the project from Mastermind to something else, like "Color guessing game" (the name Mastermind might be copyrighted or something similar)
- Improve reference implementation for Task_1_5_MastermindCheckCondition_Reference and the others: break into smaller pieces, optimise to use fewer qubits, try to reduce the number of calls to oracles.
- Add more tests. Each task should have as many tests as possible. When possible, tests should use techniques described here https://devblogs.microsoft.com/qsharp/inside-the-quantum-katas-part-2-testing-quantum-programs/ (where they make sense)
- Make sure that all tests fail at the beginning (when there is no implementation). Currently a test passes even with no implementation in Tasks.qc
- "don’t use “Task11” prefixes in the names of the tasks, only in the names of tests (since those show up in VS in alphabetical order, we have to use prefixes to force the right ordering). You probably won’t need to number things 1.X, since you only have one"
- Check that the code respects https://docs.microsoft.com/ro-ro/azure/quantum/contributing-style-guide as much as possible
- Add more explanations, examples at each task
- Add a Junyper notebook, like in the other Katas
- Update readme