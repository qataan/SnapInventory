# SnapInventory

Turn a photograph into a checked inventory list you can download. In this three-hour introductory lab for BS Artificial Intelligence at SEECS, NUST, you wire a pretrained object detector into a Python web app, test your code, and deploy it online.

**[Open the lab handout (`LAB.md`) →](LAB.md)**

Everything runs in your browser with GitHub Codespaces and deploys to Streamlit Community Cloud—no local setup, webcam, API key, or paid plan is required. The pretrained model and sample photos are included.

![SnapInventory detecting office equipment such as chairs, monitors, a keyboard, books, and a potted plant in the main sample photo.](docs/completed-example.png)

---

## Project submission

*Students: complete this section after deploying your app (see Section 7 of `LAB.md`). Answer the three questions in your own words (1–2 lines each) without using AI tools.*

- **Live app:** https://solid-yodel-qv69j44jjxgv34qgw-8501.app.github.dev/*

### Confidence threshold experiment

1. **Using the `Office equipment` sample photo, choose two confidence settings that produce different inventory results. What settings did you choose, and how did the detected objects and their counts change?**
At a lower threshold (such as 0.35), more detections pass and appear as boxes and category counts (for example, chair, book, tv, keyboard, and potted plant), whereas raising the threshold (such as 0.70 or 1.00) filters out lower-score predictions and reduces the detected objects and counts.

2. **Which function you implemented controls this behaviour, and how does it decide which detections to keep?**
 filter_predictions(predictions, threshold) in inventory.py controls this by iterating through each prediction dictionary and keeping only items where item["confidence"] >= threshold in their original order without modifying the input list.
3. **In a real warehouse, store, or lab inventory system, what practical problem could happen if this threshold were set too low or too high?**
Setting the threshold too low lets false positives inflate counts and create phantom stock, while setting it too high drops valid detections and undercounts real inventory—requiring a person to manually spot missed or wrong items.