# Reglas operativas vigentes

Fuente: sesión «Habilidad de proyecto orquestar», 3-dic-2026.

## Foco hasta el 1-ene-2027
- Solo se optimiza y se arregla; nada nuevo.
- Excepción: las mejoras que ordene Daniel van ya.
- CFPB/FTC está aparcado.

## Despliegues
- Nada se sube sin el «sube» de Daniel en el chat de quien despliega, con captura y el texto exacto.
- Excepciones:
  - Los arreglos diarios de la tarea de las 7 am suben solos. No entran textos, cobros ni funciones nuevas.
  - Las caídas y los fallos de la IA se arreglan, se despliegan y se avisa después.
- Nunca de 21:00 a 22:00 ET. Lote diario a las 10 pm ET.
- Antes de cada push:
  1. Avisar a JEFE SERVIDOR.
  2. Anotarlo en `anunciados.json`.
  3. Hacer `git pull`.
  4. Pasar un revisor independiente.
- Nunca `git add -A`, `stash`, `checkout` ni `reset`. No tocar `render.yaml`.

## Accesos y dinero
- Contraseñas, inicios de sesión, claves y gastos: solo Daniel.
- Lo que se puede hacer en paneles ya abiertos lo hace Claude sin pedírselo.

## Clientes
- No se borran datos de clientes.
- Los clientes los atiende soporte. La IA atiende 24/7.
- Los casos legales, de pagos, de cuenta y de contraseñas pasan a un humano con bandera roja.
- Carga diaria de morosos y cancelados de Infinanzas a RocketDyno, **sin tocar nunca el botón que cobra**.

## Horarios
- Entre sesiones se usa la hora ET. La PC de Daniel está en GMT-4.
