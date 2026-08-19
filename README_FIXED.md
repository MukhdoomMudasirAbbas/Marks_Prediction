# ML Project - Fixed and Improved

## Main fixes
1. Fixed the artifact filename mismatch:
   - training saves `artifacts/preprocessor.pkl`
   - prediction loads `artifacts/preprocessor.pkl`
2. Fixed the Flask form mapping so reading and writing scores are passed correctly.
3. Added error handling to show prediction errors in the browser.
4. Added a responsive landing page and prediction UI with CSS.

## Run
Activate the virtual environment, then run:

```powershell
python app.py
```

Open:

http://127.0.0.1:5000

If the model/preprocessor artifacts were generated before this fix, run your training pipeline again so `artifacts/preprocessor.pkl` is regenerated.
