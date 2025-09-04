# 📈 Invest MCP Server

Este repositorio implementa un **servidor MCP (Model Context Protocol)** especializado en **inversión y análisis financiero**. Expone herramientas para consultar precios en vivo de acciones, ETFs y criptomonedas, además de cálculos de métricas de riesgo y construcción de portafolios.

---

## 🚀 Características principales

* **Conexión híbrida de datos**:

  * Acciones y ETFs desde `yfinance`.
  * Criptomonedas desde la API pública de **CoinGecko**.
* **Herramientas MCP expuestas**:

  * `price_quote`: precios actuales + retornos 1d/7d/30d.
  * `risk_metrics`: métricas históricas (volatilidad, Sharpe, drawdown, etc.).
  * `build_portfolio`: asignación de capital según riesgo y símbolos permitidos.
  * `rebalance_plan`: plan de rebalanceo para ajustar a pesos objetivo.
* **Protocolo MCP nativo**: comunicación sobre **stdio** con mensajes JSON-RPC 2.0.
* **Configuración flexible** mediante variables de entorno.

---

## 📂 Estructura del repositorio

```
invest_mcp/
├── lib/
│   ├── __init__.py          # utilidades internas
│   └── data_live.py         # lógica de conexión a CoinGecko + yfinance
├── tools/
│   ├── __init__.py
│   ├── price_quote.py       # obtener cotizaciones
│   ├── risk_metrics.py      # métricas de riesgo
│   ├── build_portfolio.py   # asignación de portafolio
│   └── rebalance_plan.py    # rebalanceo de portafolio
├── main.py                  # entrypoint: `python -m invest_mcp.main`
├── protocol.py              # helpers para mensajes MCP JSON-RPC
├── transport_stdio.py       # transporte stdio
├── requirements.txt         # dependencias
└── .gitignore               # ignores comunes (pycache, venv, etc.)
```

---

## 🔧 Instalación

```bash
# 1. Clona el repositorio
git clone https://github.com/Diegoval-Dev/invest_mcp
cd invest_mcp

# 2. Crea y activa entorno virtual
python -m venv .venv
source .venv/bin/activate   # Linux / MacOS
.venv\Scripts\activate      # Windows PowerShell

# 3. Instala dependencias
pip install -r requirements.txt
```

---

## ⚙️ Configuración

El servidor usa variables de entorno para las APIs:

```bash
# .env.example
COINGECKO_API_KEY=CG-your-demo-or-pro-key-here
INVEST_MCP_DEBUG=1   # 0 = silencioso, 1 = logs de debug
```

Renombra `.env.example` a `.env` y edita con tu API key de CoinGecko.

> 💡 Si no tienes API key, puedes usar el **demo key** de CoinGecko. Las peticiones funcionarán pero con limitaciones.
> Es recomendable que crees tu cuenta gratuita en [CoinGecko](https://www.coingecko.com/en/api) y obtengas tu propia key.

---

## ▶️ Uso

Arrancar el servidor MCP:

```bash
python -m invest_mcp.main
```

### Ejemplo: handshake `initialize`

```bash
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18"}}' | python -m invest_mcp.main
```

### Listar herramientas disponibles

```bash
echo '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' | python -m invest_mcp.main
```

### Llamar `price_quote`

```bash
echo '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"price_quote","arguments":{"symbols":["BTC","ETH","SPY","GLD"],"useLive":true}}}' | python -m invest_mcp.main
```

Respuesta típica:

```json
{
  "quotes": [
    {"symbol": "BTC", "last": 108796.0, "ret1d": 0.0039, "ret7d": -0.0537, "ret30d": -0.0806, "currency": "USD"},
    {"symbol": "ETH", "last": 4365.1,  "ret1d": 0.0085, "ret7d": -0.0792, "ret30d": 0.1506, "currency": "USD"},
    {"symbol": "SPY", "last": 645.0,   "ret1d": -0.0060, "ret7d": -0.0004, "ret30d": 0.0205, "currency": "USD"},
    {"symbol": "GLD", "last": 318.0,   "ret1d": 0.0096, "ret7d": 0.0241,  "ret30d": 0.0498, "currency": "USD"}
  ],
  "dataSource": "live"
}
```

### Llamar `build_portfolio`

```bash
echo '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"build_portfolio","arguments":{"capital":5000,"riskLevel":2,"allowedSymbols":["SPY","GLD","BTC"],"useLive":true}}}' | python -m invest_mcp.main
```

Respuesta típica:

```json
{
  "targetWeights": [
    {"symbol": "GLD", "weight": 0.71},
    {"symbol": "SPY", "weight": 0.29}
  ],
  "allocations": [
    {"symbol": "GLD", "amount": 3579.6},
    {"symbol": "SPY", "amount": 1420.4}
  ],
  "expectedAnnualReturn": 0.33,
  "volAnnual": 0.13,
  "sharpe": 2.30
}
```

---

## 🔍 Debug y logs

Si activas `INVEST_MCP_DEBUG=1`, se imprimirán logs como:

```
[data_live] yfinance download tickers=['SPY','GLD'] period=2y interval=1d
[data_live] Auth mode: DEMO (api.coingecko.com) con demo key
```

Esto ayuda a verificar si está usando la API pública o con key.

---

## 🌐 Despliegue en la nube

Puedes desplegarlo en **Cloud Run** o **Railway** como contenedor que exponga stdio o bien adaptado a HTTP.

Ejemplo con Docker:

```Dockerfile
FROM python:3.10-slim
WORKDIR /app
COPY . .
RUN pip install -r requirements.txt
ENTRYPOINT ["python","-m","invest_mcp.main"]
```

---

## 📘 Referencias

* [CoinGecko API Docs](https://www.coingecko.com/en/api)
* [yfinance Docs](https://pypi.org/project/yfinance/)
* [Model Context Protocol Spec](https://modelcontextprotocol.io/)

---

## ✅ Checklist antes de usar

* [x] Instalar dependencias.
* [x] Configurar `.env` con tu API key de CoinGecko.
* [x] Probar `initialize` y `tools/list`.
* [x] Probar `price_quote` y `build_portfolio`.
* [x] (Opcional) Deploy en la nube.

---

## 📜 Licencia

MIT — puedes usarlo, modificarlo y desplegarlo libremente.
