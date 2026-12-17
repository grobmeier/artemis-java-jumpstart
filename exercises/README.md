# Editable exercises

For a working demonstration, use the [first local run](../README.md#first-local-run).
The exercise files contain tasks A through F. Each unfinished task exits with code 2, even after a successful build.

1. Follow the [tasks and staged hints](../docs/exercises.md) to implement your task.
2. Stop the clients and broker before rebuilding.
3. Run `mvnw.cmd -Ptraining clean verify` in the project folder.
4. Restart the broker in a separate terminal. Wait for `BROKER_READY`.
5. Run the exercise commands in the task guide. For example, `scripts\exercises.cmd A produce --count 10 --namespace task-a` runs your producer.

The public repository includes worked examples in the separate `solutions` module.
