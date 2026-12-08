# InversionBolsa — Plataforma Autónoma de Análisis Cuantitativo y Ejecución Bursátil

> Sistema en producción que escanea la bolsa de EE. UU., valida estadísticamente cada oportunidad y ejecuta/protege posiciones reales con gestión de riesgo automatizada — sin decisiones emocionales ni monitoreo manual constante.

**Autor:** Christian Leonardo Alvarez Bermudez — Ingeniero de Sistemas · Maestría en Inteligencia Artificial
**Estado:** En producción · Código fuente privado (disponible para revisión en procesos de selección)

---

## El problema

Invertir con disciplina exige escanear cientos de acciones, validar cada señal con datos, dimensionar el riesgo de cada posición y proteger el capital 23/5. Hacerlo a mano es lento, inconsistente y emocional. InversionBolsa centraliza todo ese ciclo en un solo sistema autónomo: **radar → validación estadística → ejecución → protección → analítica**.

## Capacidades clave

### Motor cuantitativo y radar
- Evaluación diaria y cada 5 minutos sobre un universo curado de acciones + rotación dinámica Top-500.
- Scoring técnico multifactorial y fuerza relativa frente al SPY.
- Simulación **Monte Carlo (5.000 escenarios)** y **Historical Replay** antes de comprometer capital.
- Detección de régimen de mercado y escudo anti-earnings (calendario de resultados + monitoreo de reportes **SEC EDGAR 8-K**).

### Ejecución multi-broker y laboratorio A/B
- Operación real vía **Charles Schwab Trader API (OAuth 2.0)**.
- Entorno de validación paralela en **Alpaca Paper Trading** con dos instancias Docker aisladas (perfil Estándar vs. perfil Turbo) y cortes estadísticos automáticos cada 30 operaciones cerradas.
- Datos de mercado en tiempo real con **cascada de failover**: Alpaca → Twelve Data → Finnhub.

### Gestión de riesgo de nivel institucional
- Tamaño de posición por volatilidad (**ATR**), topes de concentración por activo y sector, colchón mínimo de liquidez.
- **Break-even automático a +1R**, **trailing stop dinámico SMA20/ADX14** y freno diario de pérdida.
- Consistencia transaccional permanente entre el bróker y la base de datos local.

### Observabilidad y control
- Dashboard web en HTML/CSS/JS Vanilla: equity curve, profit factor, max drawdown, payoff ratio y exportación CSV.
- **Bot de Telegram (ChatOps)** bidireccional: monitoreo en vivo, alertas prioritarias y control del piloto autónomo con acciones en 1 clic.

### Seguridad y calidad
- Sesiones firmadas, protección CSRF/CORS, rate limiting contra fuerza bruta y geo-restricción por país (HTTP 403).
- Despliegue contenerizado (Docker Compose) detrás de **Traefik** con HTTPS.
- **GitHub Actions CI con +140 pruebas unitarias.**

## Stack tecnológico

`Python 3.12` · `Flask` · `Gunicorn` · `SQLite` · `HTML5 / CSS3 / Vanilla JS` · `Docker & Docker Compose` · `Traefik (HTTPS)` · `OAuth 2.0` · `REST APIs: Schwab · Alpaca · Finnhub · Twelve Data · SEC EDGAR · Telegram` · `GitHub Actions CI`

## Nota sobre el código

El repositorio de código es privado por seguridad (credenciales de bróker y lógica de estrategia). Esta página es la vitrina pública del proyecto; el código puede revisarse bajo solicitud en el marco de un proceso de selección.
