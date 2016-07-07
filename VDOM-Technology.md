## VDOM ##

VDOM (Visual Dynamic Object Model) is a technology invented by Nicolas Korboulewsky in 1997 and patented in August 1999 to be moved to Open Source in 2006 and publicaly published in 2016. The main goal of this technology was to bring to the industry all the main concept of Component oriented design for web based application but with a general extension to any other plateform like Desktop application as well as mobile. The main idear was to save time by encapsulating UI Components into reusable one. This technology is the root part of 2 mores : E²VDOM (Enhanced Event VDOM) to add an event system to the component and WHOLE (Web Hyper Object Linking & Embedding) that define a generic API System for VDOM Based applications.

The implementation of this technology run in an application server (the source code is given here).

## Principles ##

VDOM Technology is based on Software components, it consist of visuals components (Class with a rendering method) that encapsulate their own logic define by a set of attributes statically define during the design process if they are part of the general UI or dynamically evaluated by using a description language as XML.

The main job of the application server is to answer to a request by rendering all this components in a target technology (ex HTML) streamed to the client.

Each of the component support events trigged by the user & sent to the event engine of their direct container (or at least this one which difine the rendering technology they use) this is explicitely defined in E²VDOM.

VDOM is not define by any language and virtually any language can be use to implement the application server that implement VDOM technology. But in the case of this implementation we are using Python.

Each software component are stored as an XML file used by the VDOM Application server to rendre the output stream. Even if it's possible to build this file by Hand a software (VDOM Type Editor) is used to simplify the work :

![VDOM Type Editor](https://upload.wikimedia.org/wikipedia/commons/thumb/6/62/VDOM_Type_Editor.png/778px-VDOM_Type_Editor.png)

This file is kind of equivalent of Class in OOP, all this files are registered in the Application Server and used to create the instance of the component during VDOM Structure Compilation process.

## VDOM Components - Definition ##

The implementation of VDOM Technology had 2 majors steps, the first one that came with the V1 of the VDOM Application server made in 1998 and a more advanced version with the actual V2 developped from 2007.

The V1 provided mainly the encapsulation while the V2 enhance it with :  
  - Semantic separation of the components in 2 sub-types **Terminal Component** or **Container**
  - Multilingual native support
  - Self-consistant description of the component in a single XML file
  - True capability to support multi client technology while rendering according to the container (HTML, Flash, PDF, etc, ...)
  - Dynamic creation of components at Runtime
  - VDOM XML definition for serialized version of VDOM Components.

## VDOM Components - Container Type ##

<table class="wikitable sortable">
<tr>
   <td colspan="3"><center><b>Liste des composants VDOM de Type Top Level Container au 14/07/2013</b></center></td></tr>
<tr>
   <td><p><img alt="VDOM Type HTML Icon" src="http://upload.wikimedia.org/wikipedia/commons/6/69/VDOM_Type_HTML_Icon.png" width="52" height="49" data-file-width="52" data-file-height="49" /></p></td>
   <td><p>HTML Container</p></td>
   <td><p>This component is used to render HTML pages</p></td>
</tr>
<tr>
   <td><p><img alt="VDOM Type DB Schema Icon" src="http://upload.wikimedia.org/wikipedia/commons/0/0f/VDOM_Type_DB_Schema_Icon.png" width="43" height="47" data-file-width="43" data-file-height="47" /></p></td>
   <td><p>Db Schema</p></td>
   <td><p>This component represent a relational DB</p></td>
</tr>
<tr><td><p><img alt="VDOM Type Desktop Application Icon" src="http://upload.wikimedia.org/wikipedia/commons/5/53/VDOM_Type_Desktop_Application_Icon_2.png" width="50" height="52" data-file-width="50" data-file-height="52" /></p></td>
<td><p>Desktop application</p></td>
<td><p>This component is the container of a VDOM Desktop Application. This application is run by the VDOM Desktop Virtual Application</p><p></p>
</td>
</tr>
<tr>
<td>
<p><a href="/wiki/Aide:Importer_un_fichier?wpDestFile=VDOM_Type_Desktop_Application_Icon.png" class="new" title="Fichier:VDOM Type Desktop Application Icon.png">Fichier:VDOM Type Desktop Application Icon.png</a></p>
</td>
<td>
<p>Desktop Shared</p>
</td>
<td>
<p>Ce composant permet de partager des ressources communes aux applications lancées par la machine virtuelle VDOM Application Launcher.</p>
</td>
</tr>
<tr>
<td>
<p><a href="/wiki/Fichier:VDOM_Type_Search_Index_Icon.png" class="image"><img alt="VDOM Type Search Index Icon.png" src="//upload.wikimedia.org/wikipedia/commons/0/03/VDOM_Type_Search_Index_Icon.png" width="46" height="50" data-file-width="46" data-file-height="50" /></a></p>
</td>
<td>
<p>Full Text Index</p>
</td>
<td>
<p>Ce composant permet de gérer la base de données d’indexation plein texte. Il ne contient aucun composant terminal.</p>
</td>
</tr>
<tr>
<td>
<p><a href="/wiki/Fichier:VDOM_Type_Licence_Application_Icon.png" class="image"><img alt="VDOM Type Licence Application Icon.png" src="//upload.wikimedia.org/wikipedia/commons/a/a8/VDOM_Type_Licence_Application_Icon.png" width="45" height="54" data-file-width="45" data-file-height="54" /></a></p>
</td>
<td>
<p>License Container</p>
</td>
<td>
<p>Ce composant permet de gérer le licensing de l’application en accord avec le système central de gestion PIS. C’est-à-dire de savoir si cette application peut être installée ou non sur le serveur d’application VDOM. Il ne contient aucun autre composant.</p>
</td>
</tr>
<tr>
<td>
<p><a href="/wiki/Fichier:VDOM_Type_PrintToWeb_Icon.png" class="image"><img alt="VDOM Type PrintToWeb Icon.png" src="//upload.wikimedia.org/wikipedia/commons/0/09/VDOM_Type_PrintToWeb_Icon.png" width="49" height="44" data-file-width="49" data-file-height="44" /></a></p>
</td>
<td>
<p>PrintToWeb Container</p>
</td>
<td>
<p>Ce composant permet de gérer le stockage des applications utilisées dans le cadre de la technologie PrintToWeb qui est un driver d’impression générique programmable permettant de transmettre les données d’impression à l’application VDOM. Il ne supporte que deux objets terminaux&#160;: PrintToWeb Action &amp; PrintToWeb Script</p>
</td>
</tr>
<tr>
<td>
<p><a href="/wiki/Fichier:VDOM_Type_VDOM_Package_Icon.png" class="image"><img alt="VDOM Type VDOM Package Icon.png" src="//upload.wikimedia.org/wikipedia/commons/6/69/VDOM_Type_VDOM_Package_Icon.png" width="52" height="56" data-file-width="52" data-file-height="56" /></a></p>
</td>
<td>
<p>VDOM Package</p>
</td>
<td>
<p>La technologie VDOM autorise la création de composants composites par assemblage de composants terminaux dans un container spécial nommé VDOM Class. Tous les containers VDOM Class sont regroupés dans un Top Level Container nommé VDOM Package.</p>
</td>
</tr>
<tr>
<td>
<p><br /></p>
</td>
<td>
<p>WebDAV Container</p>
</td>
<td>
<p>Composant special permettant d’implémenter le protocole WebDAV dans une application VDOM. Il ne contient aucun autre composant.</p>
</td>
</tr>
<tr>
<td>
<p><a href="/wiki/Fichier:VDOM_Type_XML_Icon.png" class="image"><img alt="VDOM Type XML Icon.png" src="//upload.wikimedia.org/wikipedia/commons/1/11/VDOM_Type_XML_Icon.png" width="55" height="56" data-file-width="55" data-file-height="56" /></a></p>
</td>
<td>
<p>XML Container</p>
</td>
<td>
<p>Ce composant permet d’exposer une structure XML via l’accès à une URL. Il ne contient aucun autre composant.</p>
</td>
</tr>
</table>
