## Listado de Usuarios 

```
az ad user list --output table
```
```
az ad user list --output json | ConvertFrom-Json | 
  Select-Object displayName, userPrincipalName, userType, mail | 
  Export-Csv -Path "usuarios-actuales.csv" -NoTypeInformation
```

  ![alt text](image.png)



  ## Invitar Usuarios
  

  1. ![alt text](image-1.png)

  2. Dar permisos de la ejecución
```
  chmod +x invite-guest-users.sh
```
  3. Ejecutar script pasar como parametro el archivo de usuarios 

  ./invite-guest-users.sh users-template-bash.csv

  ![alt text](image-2.png)

  ### Verificar usuarios invitados
```
az ad user list --filter "userType eq 'Guest'" --output table
```

## Crear Resource Groups

### 1. Verificar Ssucripcion

```
az account show --query "{SubscriptionName:name, SubscriptionId:id, TenantId:tenantId}" -o table
```
### 2. Crear Resource Groups (ejecutar el script Crear_RGs.ps1):
```powershell
for ($i=1; $i -le 5; $i++) { 
  $rgName = "rg-modulo2-{0:D2}" -f $i
  az group create --name $rgName --location westeurope --output table 
}
```
### Verificar Creacion
```
az group list --query "[?starts_with(name, 'rg-modulo2-')].{Name:name, Location:location, ProvisioningState:properties.provisioningState}" -o table
```

### Resultado:
![alt text](image-3.png)

---

### Policy de Recursos Permitidos

**Objetivo**: Implementar una Azure Policy que **SOLO** permita crear Managed Disks HDD Standard de 32 GiB y deniegue cualquier otro recurso.

**Ubicación**: `03 - Policy recursos permitidos/`

#### Instrucciones:

1. **Acceder a Azure Policy** en el portal:
   - Navega a [portal.azure.com](https://portal.azure.com)
   - Busca "Policy" o "Directiva"

2. **Crear Definición de Política**:
   - Click en **Definitions** → **+ Policy definition**
   - **Definition location**: Tu suscripción
   - **Name**: `SoloDiskHDD32GB`
   - **Description**: `Solo permite la creación de Managed Disks HDD Standard de 32 GiB. Deniega cualquier otro recurso.`
   - **Category**: Crear nueva → `UCM-Practica`
   - **Policy rule**: Copiar contenido de `policy-managed-disk-only.json`

3. **JSON de la Política**:
   ```json
   {
     "mode": "All",
     "policyRule": {
       "if": {
         "anyOf": [
           {
             "allOf": [
               {
                 "field": "type",
                 "equals": "Microsoft.Compute/disks"
               },
               {
                 "anyOf": [
                   {
                     "field": "Microsoft.Compute/disks/sku.name",
                     "notEquals": "Standard_LRS"
                   },
                   {
                     "field": "Microsoft.Compute/disks/diskSizeGB",
                     "notEquals": 32
                   }
                 ]
               }
             ]
           },
           {
             "field": "type",
             "notEquals": "Microsoft.Compute/disks"
           }
         ]
       },
       "then": {
         "effect": "deny"
       }
     },
     "parameters": {}
   }
   ```

![alt text](image-4.png)

![alt text](image-5.png)


4. **Asignar la Política**:
   - **Assignments** → **+ Assign policy**
   - **Basics**:
     - Scope: Seleccionar Resource Group (ej. `rg-modulo2-01`)
     - Policy definition: Buscar `SoloDiskHDD32GB`
     - Assignment name: `Restrict-to-32GB-HDD-Disks`
   - **Parameters**: (ninguno)
   - **Remediation**: Dejar por defecto
   - **Review + Create** → **Create**

5. **Repetir asignación** para los 5 Resource Groups

#### Verificación:

Intentar crear un recurso no permitido (debe fallar):

```powershell
# Intentar crear una VM (DEBE FALLAR)
az vm create `
  --resource-group rg-modulo2-{Numero de recurso} `
  --name test-vm `
  --image Ubuntu2204 `
  --admin-username azureuser `
  --generate-ssh-keys
```

**Resultado esperado**: Error indicando que la política deniega la creación.

![alt text](image-6.png)





---

![alt text](image-7.png)


### Paso 4: Asignar Permisos RBAC

**Objetivo**: Asignar el rol **Contributor** a usuarios específicos en sus respectivos Resource Groups.

**Ubicación**: `04 - Asignar permisos RBAC/`

#### Instrucciones:

1. **Preparar el archivo CSV** (`rbac-assignments.csv`):
   ```csv
   ResourceGroupName,UserPrincipalName,SubscriptionId
    rg-modulo2-21,sergioguillenfonseca_gmail.com#EXT#@deluelmoes.onmicrosoft.com,
    rg-modulo2-21,usuario1_dominio.com#EXT#@deluelmoes.onmicrosoft.com,
    rg-modulo2-21,usuario2_dominio.com#EXT#@deluelmoes.onmicrosoft.com,
   ```
2. **Ejecutar el script de PowerShell**: Abrir consola de powershell dentro de Linux 
   ```powershell
   .\Assign-RBACRoles.ps1 -CsvPath ".\rbac-assignments.csv"
   ```

#### Funcionalidades del Script:

- ✅ Valida conexión a Azure
- ✅ Verifica columnas del CSV
- ✅ Comprueba existencia de Resource Groups
- ✅ Valida usuarios en Azure AD
- ✅ Detecta asignaciones duplicadas
- ✅ Genera archivo de resultados con timestamp


#### Resultado 
![alt text](image-8.png)

#### Verificación Manual:

```powershell
# Ver asignaciones de rol en un Resource Group
az role assignment list --resource-group rg-modulo2-01 --output table
```

**Resultado esperado**: 
- Usuarios tienen rol Contributor en sus Resource Groups
- Archivo CSV de resultados generado: `rbac-results-YYYYMMDD-HHmmss.csv`

---

### Paso 5: Crear Recursos

**Objetivo**: Verificar que los usuarios pueden crear recursos permitidos (Managed Disks 32GB HDD Standard).

**Ubicación**: `05 - Crear recursos/`

#### Instrucciones:

1. **Cambiar de cuenta** (simular usuario con Contributor):
   ```powershell
   # Desconectar cuenta actual
   az logout
   
   # Conectar como usuario con Contributor
   az login
   ```

2. **Crear un disco permitido**:
   ```powershell
   az disk create `
     --resource-group rg-modulo2-{Numero de rg} `
     --name disk-test-32gb `
     --size-gb 32 `
     --sku Standard_LRS `
     --location westeurope
   ```

   * Resultado: ![alt text](image-9.png)

3. **Intentar crear un disco NO permitido** (debe fallar):
   ```powershell
   # Disco de 64GB (DEBE FALLAR por política)
   az disk create `
     --resource-group rg-modulo2-01 `
     --name disk-test-64gb `
     --size-gb 64 `
     --sku Standard_LRS `
     --location westeurope
   ```
    * Resultado: ![alt text](image-10.png)
4. **Intentar crear otro recurso** (debe fallar):
   ```powershell
   # Storage Account (DEBE FALLAR por política)
   az storage account create `
     --resource-group rg-modulo2-01 `
     --name storagetest12345 `
     --location westeurope `
     --sku Standard_LRS
   ```
    * Resultado: ![alt text](image-11.png)



#### Verificación:

```powershell
# Listar discos creados
az disk list --resource-group rg-modulo2-01 --output table
```

**Resultado esperado**: 
- ✅ Disco de 32GB HDD creado exitosamente
- ❌ Disco de 64GB bloqueado por política
- ❌ Storage Account bloqueado por política

---

### Paso 6: Comprobar Tags

**Objetivo**: Verificar si los recursos creados tienen tags aplicados.

#### Instrucciones:

1. **Listar recursos y sus tags**:
   ```powershell
   # Listar todos los recursos con tags en un RG
   az resource list --resource-group rg-modulo2-21 --query "[].{Name:name, Type:type, Tags:tags}" --output table
   ```

    * Resultado: ![alt text](image-12.png)

2. **Ver tags de un recurso específico**:
   ```powershell
   az disk show --resource-group rg-modulo2-21 --name disk-test-32gb --query "{Name:name, Tags:tags}" --output json
   ```


3. **Añadir tags manualmente** (como administrador):
   ```powershell
   az resource tag `
     --tags Environment=Test Project=UCM-Practica CostCenter=IT `
     --resource-group rg-modulo2-21 `
     --name disk-test-32gb `
     --resource-type Microsoft.Compute/disks
   ```
    * Resultado: ![alt text](image-13.png)
#### Verificación:

```powershell
# Buscar recursos SIN tags
az resource list --resource-group rg-modulo2-01 --query "[?tags == null].{Name:name, Type:type}" --output table
```

**Resultado esperado**: Identificar recursos sin etiquetas para aplicar política de tags obligatorios.

---



### Paso 7: Policy de Tags

**Objetivo**: Aplicar una política que añada automáticamente tags obligatorios a todos los recursos.


#### Instrucciones:

1. **Buscar la política Built-in** en Azure Portal:
   - Navega a **Policy** → **Definitions**
   - Buscar: `Append a tag and its value to resources`
   - Nombre completo: **"Append a tag and its value to resources"**

    ![alt text](image-14.png)


2. **Asignar la Política**:
   - Click en **Assign**
   - **Basics**:
     - Scope: Resource Group (ej. `rg-modulo2-01`)
     - Policy definition: `Append a tag and its value to resources`
     - Assignment name: `Append-Environment-Tag`
     * ![alt text](image-15.png)
   - **Parameters**:
     - Tag Name: `Environment`
     - Tag Value: `Development`
   - **Remediation**:
     - ✅ Create a remediation task
     - ✅ Create a Managed Identity (System assigned)
   - **Review + Create** → **Create**

3. **Crear políticas adicionales** para otros tags:
   - **Tag**: `Project` → **Value**: `UCM-Practica`
   - **Tag**: `CostCenter` → **Value**: `IT-Department`
   - **Tag**: `Owner` → **Value**: `<usuario>`

4. **Aplicar remediation** a recursos existentes:
   - Navega a **Policy** → **Remediation**
   - Selecciona la asignación de política
   - Click en **Remediate**

#### Método Alternativo con CLI:

```powershell
# Asignar política built-in para tags
$policyDefinitionId = "/providers/Microsoft.Authorization/policyDefinitions/2a0e14a6-b0a6-4fab-991a-187a4f81c498"

az policy assignment create `
  --name 'Append-Environment-Tag' `
  --display-name 'Append Environment Tag to Resources' `
  --scope "/subscriptions/<SUBSCRIPTION_ID>/resourceGroups/rg-modulo2-01" `
  --policy $policyDefinitionId `
  --params '{"tagName":{"value":"Environment"},"tagValue":{"value":"Development"}}' `
  --location westeurope `
  --assign-identity `
  --identity-scope "/subscriptions/<SUBSCRIPTION_ID>/resourceGroups/rg-modulo2-01" `
  --role "Contributor"
```

#### Verificación:

1. **Crear un nuevo recurso**:
   ```powershell
   az disk create `
     --resource-group rg-modulo2-01 `
     --name disk-with-auto-tags `
     --size-gb 32 `
     --sku Standard_LRS `
     --location westeurope
   ```

2. **Verificar tags aplicados automáticamente**:
   ```powershell
   az disk show --resource-group rg-modulo2-01 --name disk-with-auto-tags --query tags --output json
   ```

**Resultado esperado**: 
- Nuevos recursos se crean automáticamente con tags
- Recursos existentes se etiquetan mediante remediation
- Compliance dashboard muestra recursos conformes

---







