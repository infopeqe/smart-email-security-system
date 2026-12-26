# Smart Email Security System

A small Flask app that checks an email for signs of spam or phishing. You paste the text into a web page, and it gives you a spam probability, a list of suspicious links and keywords, and a security score from 0 to 100.

## How it works

Each email goes through three checks:

1. A scikit-learn model estimates how likely the text is to be spam. It uses TF-IDF features.
2. A link check looks for shortened URLs (such as bit.ly), links that use a bare IP address, words like "login" or "verify" in the URL, and emails with more than three links.
3. A keyword check looks for common scam phrases such as "gift card" and "verify account".

The results are combined into one score:

```text
security score = 100 - (spam x 0.5) - (phishing x 0.3) - (keywords x 0.2)
```

| Score | Threat level |
| --- | --- |
| 80 to 100 | Safe |
| 60 to 79 | Low Risk |
| 40 to 59 | Medium Risk |
| 20 to 39 | High Risk |
| 0 to 19 | Dangerous |

## Running it

You need Python 3 and pip.

```bash
git clone https://github.com/infopeqe/smart-email-security-system.git
cd smart-email-security-system
pip install -r requirements.txt
python app.py
```

Then open http://127.0.0.1:5000 in your browser.

To check emails from the terminal, run `python predict.py`. This only does the spam check.

## Retraining the model

`train_model.py` reads `spam.csv`, which has an `email` column and a `label` column (1 means spam). It trains Logistic Regression and Random Forest, prints the accuracy of each, and saves the better one as `best_model.pkl`.

```bash
python train_model.py
```

## Project files

| Path | What it does |
| --- | --- |
| `app.py` | Flask server and the `/predict` endpoint |
| `smart_email_security_system.html` | The web page |
| `email_analysis/` | Runs the three checks and builds the result |
| `phishing_detection/` | Link checks |
| `keyword_analysis/` | Keyword checks |
| `security_score/` | Score and threat level |
| `train_model.py` | Trains and saves the models |

## Limitations

The link and keyword checks use fixed lists, so they miss anything not on them and sometimes flag normal emails. Don't rely on this as your only protection against phishing.

## License

Made by Pepe 🎗️ for educational and research purposes.

© 2026 Pepe 🎗️. All rights reserved.
