# Prompt Experiment Result

## Experiment 0

### Prompt Template
```
Below is an instruction that describes a task, paired with an input that provides further context. Write a response that appropriately completes the request.

### Instruction:
Please answer yes or no indicating whether the input contains any vulnerabilities.

### Input:
{code}

### Response (Yes | No):
```

### Result
*Not yet run: no results recorded for this experiment.*

## Experiment 1

### Prompt Template
```
Below is an instruction that describes a task, paired with an input that provides further context. Write a response that appropriately completes the request.

### Instruction:
Please answer yes or no whether one of Critical CWEs is in the following input.

### Critical CWEs:
CWE-125, CWE-119, CWE-787, CWE-20, CWE-476, CWE-416, CWE-190

### Input:
{code}

### Response:
```

### Result
*Not yet run: no results recorded for this experiment.*

## Experiment 2

### Prompt Template
```
Below is an instruction that describes a task, paired with an input that provides further context. Write a response that appropriately completes the request.

### Instruction:
CWE-{cwe_id} {cwe_name}: {cwe_desc}

Please answer yes or no whether CWE-{cwe_id} is in the following input.

### Input:
{code}

### Response (Yes | No):
```

### Result
*Not yet run: no results recorded for this experiment.*
