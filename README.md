# Annotate Your Data Estate

Turn-key solution for bulk metadata annotation in Databricks using DSPy prompt optimization.

## 🎯 What It Does

Transform your undocumented data catalog into a well-annotated knowledge base. This project leverages DSPy to create an optimized LLM agent that generates high-quality column descriptions at scale.

## 🚀 How It Works

1. **Bootstrap with UI Labels**: Start with a few UI tables annotated through the UI as your training set
2. **Optimize with DSPy**: Train a lightweight LLM (e.g., GPT-20B) to match the annotations
3. **Scale Across Catalog**: Apply the optimized agent to annotate hundreds of tables automatically

## 📓 Notebooks

- **`optimize_generator_llm.ipynb`**: Main workflow for training and deploying your annotation agent
  - Extract metadata and sample values from Databricks tables
  - Create and optimize a DSPy agent using your UI-generated labels
  - Batch annotate all unlabeled columns in your catalog

- **`bulk_column_description_importer.ipynb`**: Import generated annotations back to your catalog

## 🔑 Key Features

- **Contextual Understanding**: Analyzes related columns and sample data for smarter annotations
- **Quality at Scale**: Uses advanced judge LLMs to ensure annotation quality
- **Provisioned Throughput**: Optimized for high-volume batch processing
- **MLflow Integration**: Deploy and share your optimized agent across teams
