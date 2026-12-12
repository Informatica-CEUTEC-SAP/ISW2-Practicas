# Práctica 9 · Sesión Agéntica Documentada

**Token de propiedad:** `LEARN-CAP-849BCF83`  
**Autora:** Julissa Murcia  
**Proyecto:** PatitasSanas (`ISW2-ProyectoF`)

---

## 1. Prompts utilizados en la sesión agéntica

1. **Prompt 1 (Pipeline CI/CD y cobertura):**  
   > *"Genera un workflow de GitHub Actions para ejecutar pruebas unitarias con Jest y generar reporte de cobertura en cada push a main."*
2. **Prompt 2 (Seguridad SRI en CDN):**  
   > *"Agrega atributos de integridad Subresource Integrity (SRI) a las etiquetas script externas de Supabase en login.html y admin.html para cumplir con SonarCloud."*
3. **Prompt 3 (Refactorización de deuda técnica):**  
   > *"Refactoriza el uso de parseFloat global en index.html para resolver el code smell reportado por SonarCloud sin alterar el comportamiento de las pruebas."*

---

## 2. Qué propuso la IA en cada paso

* **En el workflow de CI/CD:** Propuso un archivo `.github/workflows/coverage.yml` utilizando `npm install` abierto sin bloqueo de versiones y sin restricción de ejecución de scripts post-instalación.
* **En las etiquetas `<script>` de Supabase:** Generó las etiquetas con `crossorigin="anonymous"` y un hash `integrity="sha384-..."` ilustrativo en lugar del digest criptográfico real del archivo servido por jsDelivr.
* **En la conversión numérica de `index.html`:** Sugirió reemplazar `parseFloat()` por `Number.parseFloat()` manteniendo la validación de campos numéricos de edad y peso.

---

## 3. Crítica fundamentada del diff (Observaciones técnicas)

1. **Instalación no determinista de dependencias (`npm install` vs `npm ci --ignore-scripts`):**  
   * **Crítica:** El diff propuesto por la IA ejecutaba `npm install` en integración continua, lo cual puede resolver versiones distintas a las probadas localmente e incluso ejecutar scripts arbitrarios de terceros durante la instalación.  
   * **Corrección aplicada:** Se sustituyó por `npm ci --ignore-scripts` apoyado en `package-lock.json`, garantizando builds deterministas y mitigando riesgos de seguridad en la cadena de suministro (*supply chain security*).
2. **Hash SRI inválido que bloqueaba la ejecución en producción:**  
   * **Crítica:** Aunque la intención de agregar `integrity` atendía la alerta de seguridad de SonarCloud, el hash generado por la IA no correspondía al binario real de `@supabase/supabase-js@2.49.1`, provocando que el navegador bloqueara el SDK y dejara inoperante el inicio de sesión en `login.html` y `admin.html`.  
   * **Corrección aplicada:** Se calculó el hash SHA-384 real del recurso publicado en CDN antes de integrar el cambio en producción.
3. **Contaminación del espacio de nombres global (ES5 vs ES6):**  
   * **Crítica:** La primera versión generada por IA usaba `parseFloat()` global, acoplando la lógica de validación al objeto `window` y generando deuda técnica en el análisis estático.  
   * **Corrección aplicada:** Se aceptó el diff hacia `Number.parseFloat()`, aplicando encapsulamiento modular de ES6 y manteniendo la cobertura completa de pruebas en Jest sin regresiones.
4. **Falta de verificación automatizada sobre el flujo autenticado (E2E):**  
   * **Crítica:** El diff de pruebas generado cubrió las funciones puras del frontend público, pero omitió pruebas de integración sobre la redirección de sesión en `admin.html`, lo que obligó a validar manualmente el ciclo completo de autenticación en producción.
