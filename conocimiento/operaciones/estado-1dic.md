# Estado de Financore a 1-dic-2026 (compilado de relevos)

Fuente: `C:\FINANCORE\relevo-1dic\COMPILADO.md`, enviado por «Habilidad de proyecto orquestar» el 4-dic. Los nombres de clientes están anonimizados. Es una foto del 1-dic: **verificar antes de usar**.

Cambios posteriores conocidos:
- HeyGen quedó cancelado el 3-dic.
- member y el robot bajan a 1c-2g el 3-dic a las 10:02 pm ET.
- member va hoy en 9ef8cce o posterior.

## Quién lleva qué
| Sesión | Lleva | Relevos para leer |
|---|---|---|
| CRM | member, CRM del consultor, robot, turnos de despliegue, Agenda, CFPB/FTC, Rescate 360 / RocketDyno | jefe-noviembre, jefe-operaciones, panel-member, agenda, skill-rea, rescate-360, cliente-con-error |
| Web | financoreplatform.com, Instagram, vídeos, Ripping | jefe-noviembre (web), videos, instagram, ripping, rescate-360 |
| IA CRM interno | crm.financore.net y su única IA (nadie más la toca) | jefa-super-ia, cliente-con-error |
| Vigilante | Vigilar, medir y proponer; no despliega | vigilantes, jefe-operaciones |

## Producción (1-dic)
| Servicio | Versión | Render |
|---|---|---|
| member | 869b524 | srv-dbkli97b9u1s73foo50g |
| CRM del consultor | ae7cd12 | srv-dbq8u0gm7kps738oj870 |
| robot | ae7cd12 | srv-dbloejifngtc738lils0 |
| web | ee271c0 (Cloudflare Pages) | financore-platform |
| CRM interno | bb7e84b | srv-dbd2o8e7bikc73ac1d50 |
| Agenda | 3b45299, base nueva vacía | srv-dbmjeg8m7kps73bhkffg |

- main de financore-demo: ee271c0.
- autoDeploy apagado en member y Agenda.

## Temas abiertos a 1-dic, por prioridad
1. 15 textos del contrato de 5 días en vivo sin que Daniel los revisara uno a uno. Él decide si se quedan.
2. El agente nuevo de WhatsApp está encendido en todos los embudos, sin respuesta real vista todavía. Tres clientes esperan respuesta.
3. Respuesta a un cliente en borrador, sin enviar.
4. Caso de un cliente: no borrar su cuenta ni sus datos; lo ve soporte.
5. Falla la copia nocturna del CRM del consultor: la base ocupa 1737 MB y el tope es de 300 MB. Hace falta un cambio de código.
6. Pagos fallidos de dos clientes ($97 y $67). Las suscripciones viejas de Financore App siguen avisando de cobros.
7. RocketDyno: 11 correos en borrador sin publicar, etiquetas `moroso_*` en 0 y la Seq B con textos viejos.
8. CFPB y FTC construido en `_wt-cfpb-ftc`, sin commit. Aparcado hasta el 1-ene.
9. Agenda: falta la cita de prueba y decidir si se copian las 10 citas de Neon.
10. Instagram sin conectar; un reel espera aprobación.
11. Bland tiene saldo negativo, así que Lía no llama cuando hay caídas.
12. claude-copy-style sin instalar.
13. Falta confirmar si se quitó el chequeo del vigilante del servidor que provoca errores 429 en member.
14. Organización de un consultor: la cuenta de su cliente está en espera en Infinanzas; falta enviar la respuesta a Credible.

Pedido de Daniel sin empezar: que la IA del CRM busque oportunidades de venta en los embudos, después de verificar el agente.

## Procesos encendidos
- Tareas programadas:
  - «Guardian del CRM y member», cada 30 min.
  - Tablero de Rocket Dyno, a las 8 am.
  - Revisión de privacidad, los días 1 y 16.
- Worker de Ripping en Ubuntu.
- Vigilante en la máquina servidor.

## Reglas comunes (coinciden con [reglas-operativas](reglas-operativas.md))
- Antes de cada push a main se avisa también al Jefe de operaciones (sesión CRM), además de a JEFE SERVIDOR.
- Decirle a Daniel lo que no se comprobó.
