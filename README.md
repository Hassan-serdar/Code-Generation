# Code-Generation

# Fine-Tuning T5-Small for Code Generation

## Project Overview

This project demonstrates the process of **fine-tuning** a pre-trained language model (`t5-small`) for a specific downstream task: **code generation**.

The goal was not to create a state-of-the-art code generator, but rather to serve as an educational exercise in using the **Hugging Face `transformers`** library to specialize a general-purpose model.

By fine-tuning `t5-small` on the `databricks-dolly-15k` instruction-following dataset, the model learns to understand context and instructions to generate relevant code snippets.

## Methodology & Pipeline

The project follows the complete fine-tuning workflow using the Hugging Face ecosystem:

1.  **Model & Tokenizer Loading:**
    * Loaded the `t5-small` model (`T5ForConditionalGeneration`) and its corresponding `T5Tokenizer` from the Hugging Face Hub.

2.  **Dataset Preparation:**
    * Loaded the `databricks/databricks-dolly-15k` dataset using the `datasets` library.
    * A `preprocess_function` was created to format the data into a prompt-engineering format suitable for T5:
      `"Given the context: {context}, generate the code for: {instruction}"`
    * The instruction serves as the input (prompt) and the `response` (code) serves as the label.

3.  **Tokenization:**
    * The preprocessed inputs and labels were tokenized and truncated to fit the model's maximum context length.

4.  **Fine-Tuning Process:**
    * **`TrainingArguments`:** Configured the training parameters (e.g., `num_train_epochs=5`, `per_device_train_batch_size=8`, `learning_rate`). These light parameters were intentionally chosen to demonstrate the fine-tuning *process* efficiently.
    * **`Trainer` API:** Used the high-level `Trainer` class from the `transformers` library to handle the entire training and evaluation loop.

5.  **Inference & Validation:**
    * The notebook demonstrates the model's capability by running inference *after* fine-tuning.
    * It also includes a "before vs. after" comparison, showing that the base `t5-small` model fails to generate code, while the fine-tuned model successfully generates a Python function based on a new prompt.

##  Technologies & Libraries Used

* **Python**
* **Core Libraries:** Hugging Face `transformers` & `datasets`
* **Model:** `t5-small` (T5ForConditionalGeneration)
* **Dataset:** `databricks/databricks-dolly-15k`
* **Training:** `Trainer` and `TrainingArguments`
* **Environment:** Jupyter Notebook

##  How to Run

1.  **Clone the repository:**
    ```bash
    git clone [YOUR_REPO_LINK]
    cd [YOUR_REPO_NAME]
    ```

2.  **Create and activate a virtual environment:**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows: venv\Scripts\activate
    ```

3.  **Install the required libraries:**
    *Make sure to create a `requirements.txt` file first.*
    ```bash
    pip install -r requirements.txt
    ```

4.  **Run the Jupyter Notebook:**
    ```bash
    jupyter notebook "CodeGeneration.ipynb"
    ```
    You can run the cells sequentially to load the data, fine-tune the model, and see the prediction examples.
