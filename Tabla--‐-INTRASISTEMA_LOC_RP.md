Esta tabla se usa para setear los datos de integración que se usan al momento de ejecutar SP.

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/HERNAN~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/HERNAN~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:9.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Consolas, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{font-weight:700;
	font-family:Consolas, monospace;
	mso-font-charset:0;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


cliente | Numero de cliente con que se va a cargar el   pedidos si es consumidor final
-- | --
id_negocio | Numero de Business ID en intrasistema
tipo | Tipo de pedido que se va a usar
lista_codi | Lista de precios
plataforma | Plataforma ID, este dato viene desde la integracion con intrasistema, se   usa para asignar diferentes vendedores, depositos o condiciones
agr_1 | ECOM
agr_2 |  
agr_3 |  
codi_vende | Codigo de vendedor
depo | Deposito de reserva
fc_b_default | Tipo de factura A
fc_a_default | Tipo de Factura B
store_id |  
base |  
tag_d | PEN
apertura_cde | Cuando es S, el SP de anticipos genera una factura adicional con el anticipo. Si es N, carga el CDE en la misma factura
tipo_compro_cde | Tipo de comprobante, que va a usar el SP cuando se hace una factura   diferente a la venta con el anticipo
tipo_anticipo | Tipo de anticipo



</body>

</html>
