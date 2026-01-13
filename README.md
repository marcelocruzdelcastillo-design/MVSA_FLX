# MVSA_FLX
Flex
flowchart TD
  A([Inicio]) --> B[Usuario ingresa a opción: Reverso Cheques Devueltos]
  B --> C[Usuario busca transacción/pago (cliente, instrumento, valor, fecha ingreso, refs, #cheque/secuencial)]
  C --> D{¿Registro encontrado y seleccionado?}
  D -- No --> D1[Mostrar mensaje: No existe registro con criterios] --> Z([Fin])
  D -- Sí --> E{¿Instrumento de pago permitido? \n (≠ E efectivo y ≠ J tarjeta)}
  E -- No --> E1[Error: Instrumento no permitido para reverso] --> Z
  E -- Sí --> F{¿Tipo de operación?}
  F -->|Crédito amortizable / postventa| G[Validaciones de crédito]
  F -->|Anticipo| H[Validaciones de anticipo]
  F -->|Factura contado| I[Validaciones de contado]

  %% --- Crédito ---
  G --> G1{¿Existe proceso que reestructura el crédito? \n(VAMI/abono capital/precancelación)}
  G1 -- Sí --> G2[Error: Crédito con proceso activo, reverso no permitido] --> Z
  G1 -- No --> G3{¿Aplica lógica Fecha Valor? \n(reverso de pago intermedio)}
  G3 -- Sí --> GV[Activar Fecha Valor: desaplicar pagos posteriores (mantener fecha real de pagos)]
  G3 -- No --> J[Continuar reverso]

  %% --- Anticipo ---
  H --> H1{¿Anticipo con pendiente 0, parcial o total?}
  H1 -- Cualquiera --> H2[Permitir reverso sin restricciones] --> J

  %% --- Contado ---
  I --> J

  %% --- Motivo ---
  J --> K[Solicitar Motivo de Reverso (UDC 03B/VR) \n(guardar código + descripción)]
  K --> L{¿Motivo seleccionado?}
  L -- No --> L1[Error: Debe seleccionar motivo] --> Z
  L -- Sí --> M[Definir Fecha de Reverso y Fecha Contable = fecha del reverso]

  %% --- Reverso estándar ---
  M --> N[Ejecutar Anulación Standard del Recibo \n(afecta AR + GL, NO afecta tablas de caja)]
  N --> O{¿Anulación standard exitosa?}
  O -- No --> O1[Error: Falló anulación standard, no se aplican cambios] --> Z
  O -- Sí --> P[Generar Asiento Diario adicional tipo doc 'JG' \nDébito/Crédito = valor del recibo \nCuenta caja original vs contrapartida banco indicada]

  P --> Q{¿Asiento JG generado correctamente?}
  Q -- No --> Q1[Rollback/Compensación: revertir anulación y registrar incidencia] --> Z
  Q -- Sí --> R[Actualizar trazabilidad en P5503001 \n- Flag reverso\n- Usuario\n- Fecha\n- Motivo (cód+desc)\n- Secuencial pago reverso]

  R --> S{¿Actualización P5503001 exitosa?}
  S -- No --> S1[Registrar incidencia y detener (revisar consistencia)] --> Z
  S -- Sí --> T{¿Es crédito?}
  T -- Sí --> U[Actualizar tabla de amortización por reverso]
  T -- No --> V[Continuar]

  %% --- Recalculo mora y fecha valor ---
  U --> U1[Recalcular mora a la fecha \n(reversar moras causadas y recalcular nuevas)]
  U1 --> W{¿Fecha Valor activa?}
  W -- Sí --> W1[Reaplicar pagos posteriores \n(ajustar cuota correspondiente, conservar fecha real de pagos)]
  W -- No --> X[Continuar]

  W1 --> X[Continuar]

  %% --- Posteo batches ---
  V --> Y[Postear batch del recibo y batch del asiento JG \n(todos los batchs de fecha valor también)]
  X --> Y

  Y --> Y1{¿Batches posteados?}
  Y1 -- No --> Y2[Error: Batch pendiente/no posteado \n(gestionar posteo y control)] --> Z
  Y1 -- Sí --> AA([Fin exitoso: Reverso contabilizado y actualizado])
