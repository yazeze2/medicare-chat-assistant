# Medicare Chat Assistant · Local LLM inference experiments

By [Yohannes Azeze (@yazeze2)](https://github.com/yazeze2) · [Timing notebook](notebooks/01_initial_inference_latency_test.ipynb) · [Data inventory](data/README.md)

How quickly can a local language model answer a Medicare question on a workstation with 4 GB of GPU memory? Before building a policy search system, I tested whether the hardware could support interactive use.

**Project status** — The first experiment measures generation time. Document retrieval, citation checking and a chat interface are planned. The notebook’s generated answers are unverified examples and should not guide coverage or billing decisions.

## What ran

The [saved notebook](notebooks/01_initial_inference_latency_test.ipynb) records one question, “What does Medicare Part B cover?”, with a maximum of 200 generated tokens per response. The workstation had 64 GB of RAM and a Quadro T1000 with 4 GB of VRAM.

| Model | Inference setup | Recorded generation time |
| --- | --- | ---: |
| Meta Llama 3 8B Instruct | Transformers, FP16 on CPU | 15.54 min |
| Meta Llama 3 8B Instruct | llama.cpp, Q4_K_M GGUF on CPU | 0.42 min (about 25 s) |
| TinyLlama 1.1B Chat | Transformers, 4-bit with automatic device placement | 0.47 min (about 28 s) |

The 8B GPU experiment ran out of memory. Switching to a quantized GGUF file with llama.cpp made the CPU path practical enough to explore further.

These are individual observations. The timers exclude model loading, the prompt formats and decoding settings differ, and the responses may have different lengths. The experiment cannot isolate the effect of the backend or establish answer quality.

## Inspect or repeat the experiment

**Without a model download**, open the timing notebook on GitHub or run this Python snippet from the repository root to extract the saved timings. It reads the notebook as JSON without executing its cells.

```python
import json
from pathlib import Path

path = Path("notebooks/01_initial_inference_latency_test.ipynb")
notebook = json.loads(path.read_text(encoding="utf-8"))
for cell in notebook["cells"]:
    for output in cell.get("outputs", []):
        for line in "".join(output.get("text", [])).splitlines():
            if line.startswith("Duration in minutes:"):
                print(line.strip())
```

In notebook order, the times are 0.47, 15.54 and 0.42 minutes.

**To repeat the CPU experiment** with your own compatible model, use Python 3.10 or later in an isolated environment.

1. Install JupyterLab and [llama-cpp-python](https://llama-cpp-python.readthedocs.io/en/latest/). The latter may require a platform-specific wheel or compiler.
2. Open the timing notebook with `jupyter lab notebooks/01_initial_inference_latency_test.ipynb` and use a fresh kernel.
3. Under **Using Llama-CPP**, set `model_path` to a local GGUF file for Meta Llama 3 8B Instruct. The recorded run used Q4_K_M. Weights are distributed separately under their model terms.
4. Run that section only, starting with its imports. Confirm the model loads before running the completion. The earlier Transformers cells have different dependencies and access requirements.

The [package directory](src/medicare_assistant) contains placeholders for ingestion and retrieval. The CLI entry declared in `pyproject.toml` has no implementation yet. The requirements file captures an earlier CUDA environment and is unnecessary for inspecting the saved results.

## What I want to measure next

The next step is retrieval-augmented generation (RAG). For each test question, I want to record the source document, applicable year and passage that supports an answer. That makes it possible to test three separate questions.

- **Retrieval** — Does the correct passage appear among the first few results?
- **Evidence** — Does the quoted passage actually support the response?
- **Latency** — How much time do retrieval and generation each add?

The [data inventory](data/README.md) distinguishes the files available here from potential additions. Use only public or synthetic questions for experiments.
