# CodSoft AI Internship Tasks

Three beginner AI projects in Python, completed for the CodSoft AI internship (2024).

| Task | Technique | Code |
|---|---|---|
| Tic-tac-toe AI | Minimax search with alpha-beta pruning | [`tic-tac-toe-ai/`](tic-tac-toe-ai) |
| Movie recommender | Content-based filtering with TF-IDF and cosine similarity | [`recommendation-system/`](recommendation-system) |
| Rule-based chatbot | String matching, regular expressions, and spaCy tokens | [`rule-based-chatbot/`](rule-based-chatbot) |

## Run it

```bash
pip install -r requirements.txt
python tic-tac-toe-ai/tictactoeai.py
python recommendation-system/recommendsys.py
python rule-based-chatbot/simple_chatbot.py
python rule-based-chatbot/regex_chatbot.py
```

The spaCy version also needs a language model:

```bash
python -m spacy download en_core_web_sm
python rule-based-chatbot/spacy_chatbot.py
```

## Notes

- **Tic-tac-toe:** you play X and enter a cell from 0 to 8. The AI searches the full game tree, so the best you can do is draw.
- **Recommender:** it ranks movies by genre similarity on a five-movie sample dataset, to show the method rather than give real recommendations.
- **Chatbots:** they answer from fixed rules and do not use a language model.
