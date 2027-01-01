# 🚀 [Tips Hindawi](https://www.tipshindawi.com/) Challenge (June–July) 2026

> 🏆 This repository is my official submission for the [ **Tips Hindawi** ](https://www.tipshindawi.com/) **Challenge (June–July) 2026**.

## 👤 Participant

| Field | Value |
| --- | --- |
| Full Name | Marwan Mohamed Ibrahim Abdelalem Elsayed |
| Project Name | Novel Beacon |
| GitHub Username | MarwanElsayed15 |
| Challenge Batch | June–July 2026 |
| Training Program | Large Language Models (LLMs) Program |
| Organization | [Edrak for Ai](https://edrak4ai.com/en) |

# 📖 Project Overview

**Novel Beacon** is an AI-powered, personalized novel recommendation system designed to help readers discover their next favorite book based on their individual reading tastes.

Readers provide their three favorite genres, a short description of what they enjoy or dislike in novels, and optionally a list of books they have previously enjoyed. The system considers deeper storytelling preferences, such as character personalities, narrative style, emotional tone, plot complexity, and recurring themes.

The system combines **Retrieval-Augmented Generation (RAG)**, **LangChain**, and a **fine-tuned Llama 3.1 8B Instruct** model to generate personalized and explainable recommendations from a catalog of 29,756 books.

### 🔍 How It Works

1. **Preference Extraction** — LangChain processes the reader's natural language input and extracts their likes, dislikes, and storytelling preferences.

2. **Semantic Retrieval** — A MiniLM embedding model converts the reader's preferences and previously liked book descriptions into a numerical representation. FAISS searches the vector database for semantically similar novels.

3. **Weighted Ranking** — Retrieved novels are ranked using semantic similarity (65%), favorite genre matching (25%), and book ratings (10%). Previously liked titles are excluded from recommendations.

4. **Recommendation Diversification** — Maximal Marginal Relevance (MMR) balances relevance and diversity, reducing repetitive recommendations and encouraging readers to explore different stories.

5. **Personalized Recommendations** — The fine-tuned language model evaluates the eight shortlisted novels and categorizes its selections into three match levels:

   - 🟢 **Strong Match** — Novels closely aligned with the reader's preferences.
   - 🟡 **Moderate Match** — Novels that satisfy several preferences with some differences.
   - 🔴 **Weak Match** — Novels that partially match the reader's interests and offer opportunities for exploration.

6. **Structured Output** — LangChain's output parser organizes the recommendations into a consistent structure, with personalized explanations and short teasers intended to avoid spoilers.

### 🧠 Model Training

The language model was fine-tuned using **480 task-specific training examples**, covering 20 primary genres, through supervised fine-tuning with LoRA and 4-bit quantization.

Fine-tuning specializes the model's recommendation and summarization behavior, while RAG provides access to actual book information. This separation allows the novel catalog to be expanded and reindexed without retraining the language model.

The goal of Novel Beacon is to make book discovery more personal, transparent, and enjoyable by helping readers understand not only **what to read next, but also why they might enjoy it.**

# ✨ Features

- Searches descriptions, considers genre order and ratings, and excludes recognized favorites.
- Requests one or two books per tier, with a reason and a short teaser for each.
- **Beyond the lectures — Maximal Marginal Relevance (MMR).** The first choice has the highest relevance score. Each next choice maximizes 0.8 × relevance − 0.2 × similarity to the closest previous choice. This gives different stories a chance to enter the eight-book shortlist. Set the weight to 1.0 in section 8 to compare with relevance alone.

# 🛠️ Technologies Used

Python, pandas, LangChain, MiniLM, FAISS, Llama 3.1 8B Instruct, Unsloth, 4-bit quantization, LoRA and TRL.

# ⚙️ Installation

1. Import [NovelBeacon_Simple.ipynb](NovelBeacon_Simple.ipynb) into Kaggle. Enable a GPU and Internet. Upload [NovelBeacon_train.jsonl](NovelBeacon_train.jsonl) as a private input using its exact filename.
2. Run the notebook once. Cell 3 adds optional summary training. Skip it for ranking only. Kaggle fetches model weights and catalog data in its cloud session.
3. After cell 8, choose **Save Version → Quick Save** and enable **Save output files** in advanced settings. Confirm the saved output includes the entire `novel_lora` folder. Keep it on Kaggle.
4. On later visits import [NovelBeacon_Inference.ipynb](NovelBeacon_Inference.ipynb), enable GPU and Internet, and attach that saved notebook output through **Add Input**. Run all cells. This loads the adapter and rebuilds the search index without training.

# 🚀 Usage

Edit these values in section 8 and rerun only that section for each reader.

```python
genres = ['Fantasy', 'Mystery', 'Thriller']
sentence = 'I enjoy clever protagonists and betrayal. I dislike heavy romance.'
liked = []
```

Use titles from the catalog’s `key` column for favorites. The notebook prints **Strong Match**, **Moderate Match** and **Weak Match** in order.

# 📸 Kaggle demo

The full run indexed **29,756 catalog entries** with one 384-dimensional MiniLM vector per entry. Each reader received an eight-book shortlist before Llama assigned the final tiers. None of the three favorite titles appeared as an exact match in its own recommendations.

| Reader and favorite | Strong Match | Moderate Match | Weak Match |
|---|---|---|---|
| [Fantasy](results/Fantasy.csv) · *Dune* | Chapterhouse: Dune<br>Dune Messiah | The House of Power<br>God Emperor of Dune | Infidel<br>Sand Daughter |
| [Thriller](results/Thriller.csv) · *Gone Girl* | My Lovely Wife<br>Blindsighted | Vengeance in Death<br>Friend of the Devil | Tin God<br>Before I Go to Sleep |
| [Romance](results/Romance.csv) · *Pride and Prejudice* | Jane Austen: The Complete Collection<br>Darcy's Story | Mansfield Park<br>The Complete Novels | Northanger Abbey<br>Captain Wentworth's Diary<br>Becoming Jane |

### Example from the thriller run

> I enjoy psychological suspense, unreliable narrators, dark secrets and unpredictable endings.

With *Gone Girl* as a favorite, the model selected *My Lovely Wife* and *Blindsighted* as strong matches. Its explanation for *My Lovely Wife* was “Combines psychological suspense with unreliable narrators, both central to your request.”

<details>
<summary>View the actual Kaggle output</summary>

![Thriller output](results/Thriller-output.webp)

</details>

| Kaggle screenshots | Preferences | Retrieval | Recommendations | Diversity comparison |
|---|---|---|---|---|
| Fantasy | [input](results/Fantasy-input.webp) | [shortlist](results/Fantasy-shortlist.webp) | [output](results/Fantasy-output.webp) | [mmr](results/Fantasy-mmr.webp) |
| Thriller | [input](results/Thriller-input.webp) | [shortlist](results/Thriller-shortlist.webp) | [output](results/Thriller-output.webp) | [mmr](results/Thriller-mmr.webp) |
| Romance | [input](results/Romance-input.webp) | [shortlist](results/Romance-shortlist.webp) | [output](results/Romance-output.webp) | [mmr](results/Romance-mmr.webp) |

# 📈 Results

### Training

A single Tesla T4 trained 41,943,040 parameters (0.52% of the model) with an effective batch size of four. The run used 400 synthetic ranking examples and 80 synthetic teaser examples. The recommendations above came from real catalog entries.

| Epochs | Steps | Trainer runtime | Mean training loss | Last logged loss |
|---|---|---|---|---|
| 1 | 120 | 440.75 seconds | 0.1820 | 0.0239 |

![Training loss by optimizer step](results/loss.png)

[Training history](results/training_history.csv) · [Cell 8 output](results/training-output.md) · [GPU](results/gpu.webp) · [Saved adapter](results/adapter.webp) · [Catalog statistics](results/catalog.webp)

### Did MMR diversify the shortlist?

For each run, I averaged cosine similarity over the 28 pairs of books in the eight-title shortlist. A lower value means the descriptions were less similar.

| Profile | Relevance only | MMR at 0.8 | New title entering the shortlist |
|---|---:|---:|---|
| Fantasy | 0.5687 | 0.5005 | Infidel |
| Thriller | 0.6425 | 0.6318 | The Guest Room |
| Romance | 0.5863 | 0.5734 | Becoming Jane |
| **Mean** | **0.5991** | **0.5686** | |

Mean similarity fell by **5.1%** across three runs. Fantasy had the largest drop, although five of its eight candidates still belonged to the Dune series. Neither training loss nor shortlist diversity measures reader satisfaction.

### Limitations and next steps

- The model returned 19 recommendations. Fantasy and thriller followed the requested tier sizes. Romance produced three Weak Matches. A future version could cap each tier at two.
- Some teasers repeated a title or author. Improve the summary examples and check generated explanations against the descriptions.
- Exact title filtering can miss collections containing a favorite. Group books by work and series before ranking.
- Ask readers to score usefulness on new profiles before reporting recommendation accuracy.

[Step-by-step guide](RUN.md)

# 📚 About the Challenge

This project was developed as part of the [**Tips Hindawi**](https://www.tipshindawi.com/) **Challenge (June–July) 2026**.

[Tips Hindawi](https://www.tipshindawi.com/) is the internships department of [**Edrak for Ai**](https://edrak4ai.com/en), and the challenge encourages participants to build real-world projects, apply practical skills, and showcase their work through GitHub.

For more information about the challenge, training programs, and upcoming batches, visit the official [Tips Hindawi](https://www.tipshindawi.com/) website.

---

# 📄 License

This project is shared for educational and portfolio purposes.
