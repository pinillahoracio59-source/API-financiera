# API-financiera
Integración con datos de mercado (Yahoo Finance)


ESTRUCTURA DEL PROYECTO

api-financiera/
│
├── main.py

├── requirements.txt

├── .env

└── README.md


1. main.py

from fastapi import FastAPI

import yfinance as yf

app = FastAPI()

@app.get("/")

def inicio():

    return {"mensaje": "API funcionando correctamente"}

@app.get("/reporte/{ticker}")

def reporte(ticker: str):

    data = yf.download(ticker, period="6mo", auto_adjust=True)

   
    close = data["Close"]

    if hasattr(close, "columns"):  
    
        close = close.iloc[:, 0]

    maximo = round(close.max(), 2)
    
    minimo = round(close.min(), 2)
    
    promedio = round(close.mean(), 2)

    return {
    
        "ticker": ticker,
        
        "maximo": maximo,
        
        "minimo": minimo,
        
        "promedio": promedio
    }

2. requirements.txt
   
   fastapi
   
   uvicorn
   
   yfinance
   
   python-dotenv
   
   pandas

 3. .env
   EMAIL=tu_correo@gmail.com

   PASSWORD=tu_password_app
   
   DESTINATARIO=correo_destino@gmail.com
   
4. .gitignore
   .env
   __pycache__/
   *.log

 5. README

API Financiera con Alertas Automáticas

## 🔹 Descripción
API REST desarrollada en Python que permite consultar datos financieros de acciones y generar alertas automáticas cuando se alcanzan precios objetivos.

## 🔹 Funcionalidades
- Consulta de métricas financieras (máximo, mínimo, promedio)
- Monitoreo de precios en tiempo real
- Envío automático de alertas por correo electrónico
- Integración con datos de mercado (Yahoo Finance)

## 🔹 Tecnologías
- Python
- FastAPI
- yfinance
- smtplib

## 🔹 Endpoints

### 📌 Obtener datos de una acción
GET /accion/{ticker}

Ejemplo:
GET /accion/AAPL

---

### 📌 Generar alerta de precio
GET /alerta/{ticker}/{precio}

Ejemplo:
GET /alerta/AAPL/200

---

## 🔹 Ejecución

Instalar dependencias:

pip install -r requirements.txt


Ejecutar servidor:

uvicorn main:app --reload


Abrir documentación interactiva:
http://127.0.0.1:8000/reporte/AAPL

---

## 🔹 Caso de uso
Simulación de monitoreo de activos financieros en tiempo real, similar a procesos utilizados en tesorería y análisis de inversiones.

---

## 🔹 Autor
Horacio González

  
