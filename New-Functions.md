## client_solve
**Definition:**
```python
def client_solve(
    args,
    task,
    current_task: str,
    ys: list,
    step: int,
    api_base: str,
    api_key: str,
    model: str,
    client_name: str,
    to_print=True,
    eval_model=None,
)
```
This function will try to solve the given ys in one step on the given client.

**Arguments:**
> args: The arguments given by the terminal.

> task: game24, wordcross, textwriting

> ys: A list containing the thought process.

> step: An int illustrating the step in the inference process.

> api_base, api_key, model: The arguments used to specify the client.

> to_print: Print the inference process on the terminal.

> eval_model: To specify the model used for evaluation.

**Return:**
> new_ys

> {steps: "infos"}

> lat_dict

> values

> select_new_ys

## client_solve_wrapper
This function is used to pass specified dict to `client_solve` function.
**Definition:**
```python
def client_solve_wrapper(args, task, current_task, ys, model_dict: dict, step: int, to_print=True):
```
**Arguments:**
> args: The arguments given by the terminal.

> task: game24, wordcross, textwriting

> ys: A list containing the thought process.

> model_dict: A specified dict given the information about the client. The dict's format is:

```python
model_list = [
    {
        "client_name": "local_client",
        "api_base": "http://127.0.0.1:11451/v1",
        "api_key": "lm-studio",
        "model": "meta-llama-3.1-8b-instruct@q4_k_m",
    },
    ...
]
```
> to_print: To print the inference process on the terminal.

**Return:**

Function `cilent_solve` passed the given arguments.

## federated_solve
**Definition:**
```python
def federated_solve(args, task, idx: int, model_list: dict, assign_func=assign_task, to_print=True):
```


