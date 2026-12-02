# Panel de demurrage — demo pública

Vista operativa del estado de demurrage de contenedores, como vitrina de proyecto (orden de Seba, 02-12-2026: GitHub es carta de presentación, queda público, pero con datos anónimos).

**⚠️ DATOS ANONIMIZADOS.** Este panel es una DEMO: los nombres de clientes, contenedores y naves son ficticios y se regeneran de forma estable en cada corrida. Nunca contiene datos reales de ninguna operación.

- `index.html` — panel (cliente)
- `datos.enc.json` — datos cifrados (AES-256-GCM) de la demo anonimizada
- `huella.txt` — huella de contenido para evitar commits vacíos

**Cómo se alimenta:** 4 fuentes (Ziyu, correos, Kargotools, EIR) → colector → anonimizador → cifrado → publicación. El paso `anonimizar.py` convierte los datos reales en ficticios antes de publicarlos; los datos reales jamás salen de la máquina donde opera.