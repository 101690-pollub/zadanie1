Autror: Piotr Warowny
Grupa: TI 6.2

Kod źródłowy (app.py):
import datetime
import requests
from flask import Flask, request, render_template_string

app = Flask(__name__)

AUTHOR = "Piotr Warowny"
PORT = 5000
START_TIME = datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")

print(f"Data uruchomienia: {START_TIME}")
print(f"Autor: {AUTHOR}")
print(f"Port TCP: {PORT}")

HTML_TEMPLATE = """
<!DOCTYPE html>
<html>
<head><title>Pogodynka</title></head>
<body>
    <h1>Sprawdź pogodę</h1>
    <form method="POST">
        <select name="city">
            <option value="52.23,21.01">Warszawa, Polska</option>
            <option value="50.06,19.94">Kraków, Polska</option>
            <option value="51.10,17.03">Wrocław, Polska</option>
            <option value="48.85,2.35">Paryż, Francja</option>
            <option value="52.52,13.40">Berlin, Niemcy</option>
        </select>
        <button type="submit">Sprawdź</button>
    </form>
    {% if weather %}
        <h3>Wynik dla wybranej lokalizacji:</h3>
        <p>Temperatura: {{ weather }}°C</p>
    {% endif %}
</body>
</html>
"""

@app.route("/", methods=["GET", "POST"])
def index():
    weather_data = None
    if request.method == "POST":
        coords = request.form.get("city").split(",")
        lat, lon = coords[0], coords[1]
        response = requests.get(f"https://api.open-meteo.com/v1/forecast?latitude={lat}&longitude={lon}&current_weather=true")
        if response.status_code == 200:
            weather_data = response.json()["current_weather"]["temperature"]
    return render_template_string(HTML_TEMPLATE, weather=weather_data)

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=PORT)

Plik Dockerfile:
FROM python:3.11-alpine AS builder

LABEL org.opencontainers.image.authors="Piotr Warowny"

WORKDIR /app
COPY requirements.txt .
RUN pip install --user --no-cache-dir -r requirements.txt

FROM python:3.11-alpine

WORKDIR /app

COPY --from=builder /root/.local /root/.local
COPY app.py .

ENV PATH=/root/.local/bin:$PATH

HEALTHCHECK --interval=30s --timeout=3s \
  CMD wget --no-verbose --tries=1 --spider http://localhost:5000/ || exit 1

EXPOSE 5000

CMD ["python", "app.py"]

Budowanie obrazu:
docker build -t 10169/zadanie1 .

Uruchomienie kontenera:
docker run -d -p 5000:5000 --name pogoda 10169/zadanie1

Uzyskanie informacji z logów:
docker logs serwer-pogoda
Wynik polecenia: zdjecie1.png

Rozmiar obrazu:
docker images
Wynik polecenia: zdjecie2.png

Liczba warstw: 
docker history 10169/zadanie1
Wynik polecenia: zdjecie3.png

Działanie programu: zdjecie4.png