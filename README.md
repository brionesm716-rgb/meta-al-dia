# Meta al Día · Simulador de avance de cuota

Mini app web creada con IA para la Clase 7 (Mini apps y webs con IA) del curso **IA Estratégica e Investigación de Mercado**.

- **Enlace público:** _pega aquí tu enlace de Vercel_ (ej. `https://meta-al-dia.vercel.app`)
- **Archivo principal:** `index.html` (todo en un solo archivo, sin instalar nada)

![Captura de la app](captura-escritorio.png)

---

## 1. Explicación del problema

En el canal mayorista, el ejecutivo de ventas sabe cuánto lleva vendido, pero no sabe rápido si **va a llegar a la cuota del mes**. Para saberlo tiene que abrir el Excel, cruzar días hábiles y hacer cálculos a mano. **Meta al Día** lo resuelve en segundos: el ejecutivo ingresa los días hábiles y su cuota y venta acumulada por grupo de clientes (Bróker, Codex, VIP), y la app le muestra el % de avance frente al ritmo esperado, la proyección al cierre, cuántas TN debe vender por día y un semáforo (en meta, en riesgo o atrasado) para decidir dónde enfocar el esfuerzo.

## 2. Ficha de la mini app

| Variable | Respuesta |
|---|---|
| Nombre | Meta al Día |
| Problema | Saber rápido si se llegará a la cuota del mes y cuánto falta vender por día |
| Usuario | Ejecutivos y jefes de ventas del canal mayorista; usan celular y Excel básico |
| Funciones | 1) Ingresar días hábiles, cuota y venta por grupo · 2) Calcular avance, proyección y TN por día · 3) Semáforo de estado por grupo y total |
| Apariencia | Estilo de tablero comercial: fondo piedra, negro y rojo ladrillo, número grande de avance, funciona en celular |
| Datos | Valores de ejemplo ficticios (3 grupos, cuotas en TN) |
| No debe | Pedir datos personales, contraseñas ni pagos; guardar o enviar datos a internet |

## 3. Prompt principal

```
Crea una calculadora web llamada "Meta al Día".

OBJETIVO: que un ejecutivo de ventas del canal mayorista sepa en segundos si va a llegar a su cuota del mes y cuánto le falta vender por día.

USUARIO: ejecutivos y jefes de ventas que usan el celular y saben Excel básico, pero no programan.

FUNCIONES:
1) Ingresar los días hábiles del mes y los días hábiles transcurridos.
2) Ingresar cuota y venta acumulada (en toneladas) para 3 grupos de clientes: Bróker, Codex y VIP.
3) Calcular para cada grupo y para el total: % de avance, ritmo esperado (días transcurridos / días del mes), proyección al cierre (venta / días transcurridos × días del mes) y toneladas por día necesarias para cerrar la cuota.
4) Mostrar un semáforo: verde si la proyección llega a la cuota, ámbar si llega entre 90 % y 99 %, rojo si queda debajo de 90 %.

APARIENCIA: estilo de tablero comercial, fondo color piedra, texto negro y acento rojo ladrillo; el % de avance total muy grande con una barra y una marca del ritmo esperado; tabla por grupo debajo. Debe verse bien en celular y en computadora.

DATOS: botón "Cargar ejemplo" con datos ficticios (25 días hábiles, 12 transcurridos; Bróker 150/64, Codex 250/128, VIP 200/82 TN) y botón "Limpiar".

RESTRICCIONES: todo en un solo archivo index.html, sin instalar nada; sin contraseñas, sin pagos, sin pedir datos personales y sin enviar datos a internet. Valida los campos: no aceptes vacíos, negativos ni más días transcurridos que días del mes, y muestra mensajes claros en español.
```

## 4. Mejora realizada tras la primera prueba

**Primera versión** (`version-1.html`): una calculadora con un solo total (cuota, venta y días) y un botón "Calcular".

**Pruebas hechas** (prompt 6.1 del cuadernillo: casos normales, campos vacíos, valores extremos):

| Prueba | Resultado en la v1 |
|---|---|
| Datos normales (620 TN, 310 vendidas, día 12 de 25) | ✅ 50 % de avance |
| Campos vacíos | ❌ Mostraba `NaN %` |
| Último día del mes (25 de 25) | ❌ "Necesitas vender `Infinity` TN por día" |
| Venta mayor a la cuota | ❌ "Necesitas vender `-16` TN por día" |
| Cuota negativa | ❌ Aceptaba el dato y mostraba `-200 %` |
| ¿Voy bien o mal? | ❌ No comparaba con el ritmo esperado |

**Mejora pedida:**
> Encontré un problema en la app. Qué hice: dejé campos vacíos, puse el último día del mes y una venta mayor a la cuota. Qué esperaba: mensajes claros. Qué pasó: aparece NaN, Infinity y TN negativas por día. Corrígelo validando los campos, y además agrega el desglose por grupo de clientes (Bróker, Codex, VIP), la comparación contra el ritmo esperado y un semáforo de estado. Mantén el resto igual.

**Cómo cambió la app (v2):** ahora valida cada campo y marca en rojo el dato que falla, muestra "Cuota cumplida" o "Mes cerrado" en vez de números sin sentido, compara el avance con el ritmo esperado (barra con marca roja), desglosa por grupo de clientes y agrega un semáforo. Si un grupo tiene un dato inválido, el total no se calcula para no engañar.

![Error en la primera versión](prueba-v1-error.png)

## 5. Cómo usarla

1. Abre el enlace (o `index.html` en tu navegador).
2. Pulsa **Cargar ejemplo** para ver cómo funciona, o **Limpiar** para poner tus datos.
3. Escribe los días hábiles y la cuota y venta de cada grupo: los resultados se actualizan solos.

## 6. Revisión de seguridad

- Sin contraseñas, claves ni enlaces privados.
- Solo datos de ejemplo ficticios; sin nombres de clientes.
- No pide ni procesa pagos.
- Los datos que escribe el usuario solo se recuerdan en su propio navegador y no se envían a ningún lado.

## Archivos del repositorio

| Archivo | Qué es |
|---|---|
| `index.html` | App final (v2), la que publica Vercel |
| `version-1.html` | Primera versión, antes de la mejora |
| `README.md` | Este documento (entregable) |
| `captura-escritorio.png` / `captura-celular.png` | Capturas de la app |
| `prueba-v1-error.png` | Error encontrado en la primera prueba |
