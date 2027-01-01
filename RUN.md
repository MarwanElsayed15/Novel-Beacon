# Novel Beacon on Kaggle

Unzip the project first. In [Kaggle Code](https://www.kaggle.com/code), create a notebook and use **File → Import Notebook** to import the indicated file. Enable Internet in settings.

## A. Train once and generate Strong, Moderate and Weak matches

1. Import **NovelBeacon_Simple.ipynb**. Select a GPU and enable Internet.
2. Choose **Add Input → Upload** and attach **NovelBeacon_train.jsonl** as a private dataset. Preserve the filename. The catalog loads automatically.
3. Run code cells 1–8 in order. Cell 3 includes the optional 80 teaser examples. Skip it to use only the 400 ranking examples.
4. After training finishes, check **Output → novel_lora** for adapter_config.json, adapter weights and tokenizer files. Choose **Save Version → Quick Save**, enable **Save output files** in advanced settings and confirm the folder appears in the saved version. No local model download is needed.
5. Continue with cells 9–14 to index the full catalog and prepare the chains. In section 8 enter the following in the first three variables, leaving the rest of the cell intact.

```python
genres = ['Mystery', 'Thriller', 'Crime']
sentence = 'I like missing people, psychological suspense and dark family secrets.'
liked = ['Gone Girl']
```

6. Run the four cells of section 8. The first shows preferences, the second lists eight candidates, the third parses the response and the fourth prints the tiers and saves **NovelBeacon_recommendations.csv**. Save the output or take a screenshot for the final demo. The CSV is replaced on each request.
7. Change the three inputs and rerun only section 8. For no favorites enter an empty list. Use exact catalog keys for titles.

## B. Return another day

1. Import **NovelBeacon_Inference.ipynb** with GPU and Internet enabled.
2. Under **Add Input**, select the saved training notebook output with its novel_lora folder. No training file is needed.
3. Run through section 7 once to reload the adapter and rebuild the index. Repeat section 8 for each reader.

See [the README](README.md) for recorded full-catalog Kaggle results and screenshots.
