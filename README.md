# Coffee Shop Morning Simulator

A small Flask page that simulates one morning (7:00 to 11:00 AM) at a coffee shop with a single barista. Customers arrive at random (about one every three minutes), service takes 1 to 4 minutes, and the page charts how long each customer waited. Every page load runs a new random morning.

Built for OMIS 107 (Santa Clara University, fall 2026), following the course labs.

**Tools:** Python, Flask, NumPy, Matplotlib

## Run it

```
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
flask --app app run
```
