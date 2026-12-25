# El precio de la vivienda en Madrid

**Pruébala aquí: <https://tfg-eloy-celaya.streamlit.app>**

Si lleva un tiempo sin uso, la app estará dormida: pulsa «Yes, get this app back up!» y espera un momento.

> **In English:** the interactive app for my bachelor's thesis in Statistics and Business at Universidad Carlos III de Madrid. It shows how housing prices have changed in the Madrid region since 1995 and estimates the asking price of a home in the city of Madrid with an XGBoost model (cross-validated R² of 0.95 on the log of the price). The app and the rest of this README are in Spanish.

La app de mi Trabajo de Fin de Grado en Estadística y Empresa (UC3M). Permite ver cómo ha cambiado el precio de la vivienda en Madrid y estimar el de un piso concreto. El análisis y el entrenamiento de los modelos están en [TFG-Eloy-Celaya-Lopez](https://github.com/ecelaya/TFG-Eloy-Celaya-Lopez).

![Página de predicción: características de la vivienda, dirección y precio estimado](docs/prediccion.jpg)

## Qué puedes hacer

- **Datos:** consultar las tablas que usa el trabajo, con su fuente.
- **Análisis histórico:** comparar España y la Comunidad de Madrid desde 1995, los municipios de más de 25.000 habitantes desde 2005 y los distritos de la capital desde 2007. Incluye un mapa animado por años.
- **Modelización:** ver las variables del modelo y la comparación de los cinco algoritmos probados.
- **Predicción de precio:** estimar el precio de una vivienda a partir de su superficie, habitaciones, baños, planta, ubicación y equipamientos.

Desde la página de inicio se puede descargar la memoria completa en PDF.

## Qué tener en cuenta al usar la predicción

- Solo sirve para la **ciudad de Madrid**. Si la ubicación queda claramente fuera, la app no calcula el precio.
- Aprendió de **anuncios de 2023**: estima precios de oferta de ese año, no precios de venta ni actuales.
- Pulsa **Usar dirección** antes de predecir. Si no, se usa un punto de referencia en el centro.
- La dirección que escribas se envía a Nominatim, el buscador de OpenStreetMap, para obtener sus coordenadas.
- Es una estimación orientativa, no una tasación.

## Ejecutar en local

Hace falta Python 3.12. En Windows, con PowerShell:

```powershell
git clone https://github.com/ecelaya/Streamlit_App_TFG.git
cd Streamlit_App_TFG
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m streamlit run Inicio.py
```

En macOS o Linux, crea el entorno con `python3.12 -m venv .venv` y usa `.venv/bin/python` en los dos últimos comandos. La app se abre en <http://localhost:8501>.

## Estructura

```text
Inicio.py              Página de inicio y descarga de la memoria
pages/                 Las otras cuatro páginas
data/                  Datos ya tratados
modelo_xgb_final.pkl   Modelo XGBoost entrenado
requirements.txt       Dependencias
```

Las versiones de scikit-learn, XGBoost y joblib están fijadas, porque el modelo guardado depende de ellas.

## Fuentes de los datos

- **Valor tasado por municipio:** Ministerio de Vivienda y Agenda Urbana
- **Precio por distrito:** Colegio de Registradores
- **Límites municipales:** Instituto Geográfico Nacional
- **Anuncios para el modelo:** [Madrid real state prices](https://www.kaggle.com/datasets/alefernandezarmas/madrid-real-state-prices), en Kaggle

## Autor

Eloy Celaya López · [Portfolio](https://www.ecelaya.com/) · [LinkedIn](https://www.linkedin.com/in/eloy-celaya-lopez/)
