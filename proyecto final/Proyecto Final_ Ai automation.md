**Proyecto Final: Agente Autónomo con RAG en n8n**

**Paso 1: Definición del Caso de Negocio**

* **Proceso automatizado: Gestión de cuenta corriente mayorista entre nuestra fábrica y el cliente DOMENICA. El agente recibe mensajes por Telegram o Gmail, responde políticas comerciales, verifica transferencias contra remitos cargados (identificados exclusivamente por fecha de remito), acredita pagos en Google Sheets, envía una Factura A en HTML por correo y deriva reclamos o devoluciones (DERIVAR).**  
* **Justificación de RAG: Separa las políticas comerciales dinámicas (alias bancario, descuentos por pronto pago y reglas operativas en Google Docs) de los movimientos contables (Google Sheets). Esto evita alucinaciones en datos sensibles y permite actualizar condiciones sin tocar el flujo ni el prompt.**  
* **Cálculo del ROI estimado:**  
  * **Proceso manual: 60 gestiones/mes $\times$ 12 min \= 12 hs/mes (\$144 USD/mes a \$12 USD/h).**  
  * **Proceso automatizado: Resuelve el 85% automáticamente, ahorrando 10,2 hs/mes (\$122,40 USD/mes).**  
  * **Costos: Inversión inicial única de \$200 USD (8 hs de desarrollo) \+ \$6,50 USD/mes operativos (infraestructura \+ tokens API).**  
  * **Retorno: Ahorro neto de \$115,90 USD/mes, recuperación en 1,7 meses y ROI del 595% en el primer año.**

**Paso 2: Configuración del Workflow en n8n**

1. **Entradas Múltiples / Disparadores: Telegram Trigger (Edit Fields) y Gmail Trigger (Edit Fields1) normalizan el mensaje entrante y el session\_id para alimentar un único flujo multicanal.**  
2. **Arquitectura RAG y Herramientas:**  
   * **RAG (Google Docs): Recupera el manual de políticas comerciales y reglas de negocio antes de responder o ejecutar acciones.**  
   * **Base Transaccional (Google Sheets): Consulta (Get row(s)) para validar la existencia previa del remito por fecha y registra (Append row) únicamente pagos validados.**  
3. **AI Agent y Memoria: Nodo AI Agent con Simple Memory dinámica (compatible con sesiones de Telegram y Gmail) y un System Prompt estructurado que exige validación por fecha de remito, emite FACTURA para disparar el correo HTML y etiqueta DERIVAR ante devoluciones o reclamos de saldo para el enrutador Switch.**  
4. **Integración de Modelo (Gemini 2.5 Flash): Elegido por su alta precisión en Tool Calling encadenado (Docs \+ Sheets), baja latencia para atención en tiempo real, compatibilidad nativa con el ecosistema Google y bajo costo operativo por token.**

**Paso 3: Manejo de Excepciones y Salida**

* **Salidas Funcionales Multicanal:**  
  1. **Actualización Contable (Google Sheets): Registra cada transferencia validada en la planilla Datos\_n8n asociándola a su fecha de remito.**  
  2. **Facturación Automática (Gmail): Cuando la respuesta del agente incluye la etiqueta FACTURA, envía un correo electrónico con una Factura A renderizada en HTML con los datos dinámicos de la operación.**  
  3. **Respuesta Conversacional (Telegram): Devuelve al cliente la confirmación del pago, consulta de saldo o política comercial en tiempo real.**  
* **Control de Errores y Excepciones:**  
  1. **Enrutamiento Condicional (Switch): Evalúa la salida del agente en 3 ramas:**  
     * **Rama DERIVAR: Detecta devoluciones de mercadería, reclamos de saldo o datos inválidos y dispara una notificación inmediata al nodo alerta critica en Telegram para intervención humana sin alterar la planilla.**  
     * **Rama FACTURA: Activa el envío de la factura HTML por Gmail únicamente tras una acreditación exitosa.**  
     * **Rama Estándar: Envía respuestas informativas o rechazos controlados (ej. pago imputado a una fecha sin remito).**  
  2. **Salida de Error del Agente (Error Output): El nodo AI Agent cuenta con salida dedicada para capturar fallos de API (Google Docs/Sheets), timeouts o respuestas nulas del LLM, evitando la caída silenciosa del flujo.**  
  3. **Tolerancia Multicanal en Memoria: Expresión condicional en Simple Memory que resuelve dinámicamente el Session ID según el trigger activo (Telegram o Gmail), previniendo errores por campos nulos entre canales.**

