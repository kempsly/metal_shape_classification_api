```markdown
# Metal Shape Classification API

![Python](https://img.shields.io/badge/python-3.8+-blue)
![Flask](https://img.shields.io/badge/flask-2.3.2-green)
![TensorFlow](https://img.shields.io/badge/tensorflow-2.18.0-orange)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

A REST API built with **Flask** for classifying metal shapes in images. Powered by **MobileNetV3Large** trained on 14 distinct metal shape classes.

---

## **Features**

- Predict metal shape from an image URL or uploaded file
- Returns top 3 predictions with probabilities
- Health check endpoint to verify API status
- Easy deployment with Docker or cloud platforms (Render, Heroku, etc.)

---

## **Class Names**

The model predicts **14 classes**:

```

\['asscher', 'baguette', 'cushion', 'emerald', 'flower', 'heart',
'marquise', 'oval', 'pear', 'princess', 'radiant', 'round', 'star', 'trillion']

````

---

## **Quick Start**

### **1. Clone the repository**

```bash
git clone https://github.com/kempsly/metal_shape_classification_api.git
cd metal_shape_classification_api
````

### **2. Install dependencies**

```bash
pip install -r requirements.txt
```

*If `requirements.txt` is missing, install manually:*

```bash
pip install flask tensorflow pillow requests
```

### **3. Set the model path (optional)**

By default, the API uses:

```bash
MODEL_PATH='model/best_metal_shape_model.keras'
```

Override with an environment variable:

```bash
export MODEL_PATH=/path/to/your/model.keras
```

### **4. Run the API**

```bash
python app.py
```

Default port: `5002`. Change with:

```bash
export PORT=8080
```

---

## **API Endpoints**

### **1. Health Check**

```http
GET /health
```

**Response Example:**

```json
{
  "status": "ok"
}
```

---

### **2. Predict Metal Shape**

```http
POST /predict
Content-Type: application/json
```

**Request Body (Image URL):**

```json
{
  "url": "https://example.com/image.jpg"
}
```

**OR** upload a file via form-data with key `file`.

**Response Example:**

```json
{
  "success": true,
  "predictions": [
    {"class": "silver", "probability": 0.9545},
    {"class": "white_gold", "probability": 0.0115},
    {"class": "platinum", "probability": 0.0104}
  ]
}
```

---

### **3. Example cURL Commands**

**Health Check:**

```bash
curl https://metal-color-classification-api-3.onrender.com/health
```

**Predict using Image URL:**

```bash
curl -X POST -H "Content-Type: application/json" \
-d '{"url": "https://www.kalkstore.com/cdn/shop/files/KAJWNEC030-SILV-20_700x.jpg?v=1726803437"}' \
https://metal-color-classification-api-3.onrender.com/predict
```

**Predict using File Upload:**

```bash
curl -X POST -F "file=@/path/to/image.jpg" \
https://metal-color-classification-api-3.onrender.com/predict
```

---

## **Deployment Notes**

* Make sure the `MODEL_PATH` points to the trained model.
* The API returns **top 3 predictions** with probabilities rounded to 4 decimals.
* Can be deployed on **Render, Heroku, or any Flask-compatible cloud service**.

---

## **License**

MIT License

---

## **Contact**

For questions or contributions, contact **Kempsly Silencieux**.

```

---
