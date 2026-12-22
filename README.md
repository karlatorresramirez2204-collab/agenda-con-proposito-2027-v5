# Agenda con propósito 2027 · v5 para probar

Versión para identificarla y probarla antes de subirla. Prototipo simplificado pedido por Karla el 2026-12-21: la versión completa se
sintió complicada, con ventanas chicas y demasiados módulos. Esta versión deja
solo **Hoy, Calendario, Notas y Más** a la vista, con tarjetas y letra
grandes. Finanzas, Pedidos, Compras, Metas, Recordatorios, Ánimo, Frases y Ajustes
quedan guardados en el botón **Más**.

No reemplaza la agenda actual (`agenda-con-proposito/`): es un prototipo
aparte, con sus propios datos (`agendaSimpleV1`), para probarla y decidir.

## Qué trae

- Entrada rápida sin contraseña: Entrar a mi agenda / Ver calendario.
- Hoy: bienvenida AGENDA 2027 una vez al día, planner rosa con mes grande,
  próximos 7 días y anotar rápido. Sin dinero al frente: Finanzas solo se
  ve entrando a Más, para no estresar.
- Calendario Día | Semana | Mes | Año, editable, navegar hacia atrás,
  stickers de fechas importantes visibles como emoji en la vista Año.
- Finanzas: ingresos con diezmo automático del 10% (día/semana/mes/total),
  entregas de diezmo (también parciales), ofrendas, balance libre, ahorro,
  compras ligadas sin duplicar.
- Notas rápidas con búsqueda.
- Más: Pedidos/Trabajo con anticipo, saldo y cobro que entra solo a
  Finanzas; Compras; Metas con avance; Recordatorios con aviso; Ánimo con
  emojis; Frases para compartir; Ajustes con foto, estilo y respaldo.
- Estilos: Romántico cerezo (por defecto), Alegre y Sobrio.
- Tipo Mujer de fe / General (en General, el apartado del 10% es opcional).
- PDF para descargar/imprimir, compartir resumen, exportar/importar respaldo.
- Datos guardados en el celular (localStorage). Sin cuentas ni servidor.

## Subirla a GitHub Pages (aparte, en su propio repo)

1. Crea un repo nuevo, por ejemplo `agenda-con-proposito-2027`.
2. Sube a la raíz los archivos de esta carpeta: `index.html`,
   `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`.
   (O descomprime `agenda-con-proposito-2027-v5.zip` y sube su contenido.)
3. En el repo: **Settings → Pages → Build and deployment → Deploy from a
   branch → main → / (root)** y guarda.
4. En 1 o 2 minutos GitHub te da el enlace
   `https://tuusuario.github.io/agenda-con-proposito-2027/`.

No la subas al mismo repo de la agenda completa ni al de varones: usan los
mismos nombres de archivo y una borraría a la otra.

## Instalarla en el celular como app

- Android (Chrome): abre el enlace → menú ⋮ → **Instalar app** o
  **Agregar a pantalla de inicio**.
- iPhone (Safari): abre el enlace → Compartir → **Agregar a inicio**.

Queda con su ícono de cerezo y se abre a pantalla completa.

## Límites honestos

- Los datos viven en cada celular por separado; no se sincronizan entre
  teléfono y computadora hasta conectar cuentas/base de datos.
- Los avisos de recordatorios suenan con la agenda abierta o instalada y
  con permiso; con la app totalmente cerrada no hay aviso en segundo plano.
- El PDF se genera con la opción “Guardar como PDF” del celular.


## v3 (21 dic 2026)
Menú: Hoy, Calendario, Notas y Más. Finanzas vive en Más. Frases bonitas se descargan/envían como tarjetita imagen PNG (cuadrada o vertical).

## v5 para probar (22 dic 2026)
Nombre visible: **Agenda con propósito 2027**. Marcador en pantalla: “Agenda con propósito 2027 · v5 para probar”. Bienvenida AGENDA 2027 en colores pastel al abrir, una vez al día. Sin dinero al frente.
