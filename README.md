# oci-vm-hunter

Cazador de capacidad de Oracle Cloud. Un workflow de GitHub Actions se ejecuta **cada 15 minutos** e intenta crear la VM `vm-apis` (ARM `VM.Standard.A1.Flex`, 1 OCPU / 6 GB RAM, free tier) hasta que Oracle tenga capacidad disponible. Cuando lo consigue, el workflow **se auto-desactiva** y nunca crea duplicados (comprueba antes si la VM ya existe).

## GitHub Secrets necesarios

Configúralos en **Settings > Secrets and variables > Actions**:

| Secret | Descripción |
|---|---|
| `OCI_CLI_USER` | OCID del usuario de OCI |
| `OCI_CLI_TENANCY` | OCID del tenancy |
| `OCI_CLI_FINGERPRINT` | Fingerprint de la API key |
| `OCI_CLI_KEY_CONTENT` | Contenido de la clave privada de la API (PEM) |
| `OCI_CLI_REGION` | Región, en este caso `eu-madrid-3` |
| `VM_SSH_PUBLIC_KEY` | Clave pública SSH para acceder a la VM |

## Lanzamiento manual

Pestaña **Actions** → workflow **"Cazador de capacidad OCI - vm-apis"** → **Run workflow**.
