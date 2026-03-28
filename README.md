# 📈Divergencia entre Momentum y Tendencia

Riesgo de “Bull Trap” Sectorial

Este proyecto implementa una consulta SQL que identifica divergencias bajistas tempranas a nivel sectorial, donde la tendencia de precios sigue siendo alcista, pero el momentum comienza a deteriorarse.

La señal apunta a detectar agotamiento interno antes de que el precio confirme la reversión.

## 🧠Idea central

Una tendencia puede seguir subiendo incluso cuando:
- la fuerza interna se debilita
- los compradores nuevos escasean
- el movimiento depende de inercia

Este proyecto busca exactamente ese punto:
- El precio marca nuevos máximos, pero el RSI ya no acompaña.

Ese desacople suele preceder bull traps.

## ⚠️Valor de negocio

Alerta temprana de riesgo de reversión

Útil para:
- tomar ganancias
- reducir exposición sectorial
- ajustar stops

Complementa análisis de tendencia tradicional

## 🗄️Estructura de datos esperada

- tickers
- campo	descripción
- ticker_id	Identificador del activo
- sector	Sector económico
- indicadores_tecnicos
- campo	descripción
- ticker_id	Identificador
- fecha	Fecha
- rsi_14	RSI de 14 períodos
- sma_50	Media móvil simple de 50 períodos
- sma_200	Media móvil simple de 200 períodos
- precios_diarios
- campo	descripción
- ticker_id	Identificador
- fecha	Fecha
- close	Precio de cierre

## ⚙️Lógica de la consulta

- Filtra sectores en tendencia alcista (SMA 50 > SMA 200)

Detecta días donde:
- el precio sube respecto al día previo
- el RSI cae respecto al día previo

Exige RSI aún alto (> 60), para evitar falsas divergencias débiles

## 🔎Interpretación de resultados

- Precio en máximos crecientes → tendencia aún intacta
- RSI en máximos decrecientes → agotamiento

Implica:
- menor participación
- distribución silenciosa
- alta probabilidad de corrección

## 🚀Posibles extensiones

- Confirmar con volumen decreciente
- Medir persistencia de la divergencia
- Aplicar por industria en lugar de sector
- Combinar con kurtosis o ADX

## 📝Notas finales

- Señal de advertencia, no de timing exacto
- Funciona mejor en fases maduras del ciclo
- Ideal para gestión de riesgo proactiva

## 👤Autora
Flavia Hepp Proyecto de SQL aplicó un análisis de riesgo basado en eventos.

***
🐂 **El precio sigue subiendo… pero el momentum ya no lo acompaña. ¿Bull trap en formación?**

Hay momentos en el mercado donde todo parece alineado:

📈 Tendencia alcista clara (SMA 50 > SMA 200)
💰 Precios haciendo nuevos máximos

Pero debajo de la superficie… algo cambia.

---

⚠️ El detalle clave:

👉 El **RSI empieza a hacer máximos cada vez más bajos**
👉 Mientras el **precio sigue subiendo**

💡 Esto es una **divergencia bajista de momentum**.

---

🧠 ¿Qué significa realmente?

* La fuerza compradora se está debilitando
* Cada nuevo máximo tiene menos convicción
* El mercado sigue subiendo… pero con menos “energía”

---

🚨 Este patrón suele anticipar:

✔️ Agotamiento de tendencia
✔️ Falsos breakouts
✔️ Posibles **bull traps**

---

📉 Insight clave:
**Las tendencias no mueren cuando el precio cae…
mueren cuando pierden momentum.**

---

🔍 En este análisis detecté sectores donde:

* La tendencia sigue siendo alcista
* Pero el momentum ya muestra señales de fatiga

---

En trading, lo importante no es solo ver la tendencia…
sino detectar cuándo empieza a fallar.

#Trading #Quant #DataScience #Momentum #RSI #BullTrap #AnálisisTécnico #Finanzas
