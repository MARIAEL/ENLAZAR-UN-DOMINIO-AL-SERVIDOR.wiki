###OBTENER IP SERVIDOR  

Abrimos sesión en Bitnami y accedemos a la consola de nuestro servidor.  
Copiamos la IP del servidor.  

###ABRIR GESTOR DE DOMINIO  

Vamos a nuestro gestor de dominio y abrimos sesión.  
- Seleccionamos **configuración DNS**  
- Donde pone **Registro A" (dirección IPV4)** pegamos la IP de nuestro servidor (obtenida en Bitnami).  
- **Aceptar ajustes**  

###VAMOS AL NAVEGADOR Y PONEMOS DOMINIO NUEVO.  

Aparece la pantalla de Bitnami "CONGRATULATIONS"  

###CONECTAR CON EL SERVIDOR CON CYBERDUCK  

Vamos a home/bitnami/apps/miweb/htdocs/site/config.php  

**1.- Editamos el archivo config.php del modo siguiente:**  

$config->httpHosts = array('miweb.es', 'www.miweb.es');  

**2.- Editamos el archivo oculto .htaccess**  

Para ello vamos a /site/ y seleccionamos "visualización" -> mostrar archivos ocultos  

- Seleccionamos .htaccess -> acción -> editar y seleccionamos Sublime Text  

  _Para configurado como predeterminado en Cyberduck ir a  _
  _Editar-> Preferencias-> Editor Externo-> seleccionar un editor por defecto-> Sublime Text-> usar el editor por defecto  _




