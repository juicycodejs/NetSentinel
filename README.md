# AI-Based Intrusion Detection System (IDS)

This project implements a machine learning-based Intrusion Detection System using the NSL-KDD dataset to identify anomalous network activity. A Django web app classifies network traffic as **Normal** or **Anomaly**, either from a form or from packets captured live.

## 🚀 Features
- **Predict:** enter a connection's details and classify it
- **Monitor:** start and stop a live packet sniffer from the browser
- **History:** past predictions, with a chart of anomalies over time
- **JSON API** for submitting traffic from other tools

## 🧠 Tech Stack
- Python 3.10
- Django
- XGBoost, scikit-learn
- Pandas, NumPy
- Scapy (optional, for live capture)

## 🔧 How to Run

Run these from the repository root, ideally inside a virtual environment:

```bash
pip install -r requirements.txt
python ids_project/manage.py migrate
python ids_project/manage.py runserver
```

Then open http://127.0.0.1:8000/. The trained model is included, so no training is needed.

The pages load Bootstrap and Chart.js from a CDN, so styling and charts need internet access.

### Live packet capture (optional)

Scapy is not in `requirements.txt`, so install it separately:

```bash
pip install scapy
```

Capturing packets needs administrator/root rights and a capture library: `libpcap` on Linux and macOS, or [Npcap](https://npcap.com/) on Windows. Only capture traffic on networks you are allowed to monitor.

With the server running, start the sniffer in a second terminal with administrator/root rights:

```bash
python src/local_sniffer.py
```

Use `--iface`, `--filter` and `--count` to narrow the capture, or `--help` for all options. The **Monitor** page runs the same script, but only works if the Django server itself has those rights.

### API

```bash
curl -X POST http://127.0.0.1:8000/api/sniffer/predict/ \
  -H "Content-Type: application/json" \
  -d '{"protocol_type":"icmp","service":"other","flag":"SF","src_bytes":1032,"dst_bytes":0}'
```

```json
{"predicted_label": 1, "predicted_class": "Anomaly"}
```

## ⚙️ Configuration

Set these as environment variables:

| Variable | Default | Purpose |
| --- | --- | --- |
| `SECRET_KEY` | an insecure key in `settings.py` | Always set your own when deploying |
| `DEBUG` | `False` | Set to `True` for detailed error pages in development |
| `DATABASE_URL` | SQLite at `ids_project/db.sqlite3` | Use another database, such as Postgres |

The pages and API have no login, and `ALLOWED_HOSTS` accepts any host. Restrict both before exposing the app publicly.

## 📊 Dataset and model
- Dataset: [NSL-KDD](https://www.kaggle.com/datasets/hassan06/nslkdd) (Network Intrusion Detection dataset)
- Model: XGBoost classifier, 79% accuracy on the NSL-KDD test set (`artifacts/reports/metrics.json`)

**Limitation:** the model was trained on 41 features, but the form and sniffer supply only 5. The rest are filled with fixed defaults, so the accuracy above does not carry over to live predictions, and attacks can be reported as Normal.

## 🙏 Credits

Based on [ai-intrusion-detection-system](https://github.com/MNINS005/ai-intrusion-detection-system) by MNINS005.
