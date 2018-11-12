### Salva no log de erros mas não mostra o erro pro usuário
```
ErrorStore.LogExceptionWithoutContext(new Exception("Erro monstruoso que assusta usuários", ex.InnerException));
```
### Função para fazer upload de arquivos por Dropdown ([Opções dos Atributos](https://github.com/blueimp/jQuery-File-Upload/wiki/Options))
```
$(function () {
	//Quando o usuário arrastar um arquivo pro elemento Upload.
	$('#upload').fileupload({
		// Url do lado server que vai receber o arquivo
		url: '/Services/' + XYZService.Methods.Upload,
		type: 'POST', 
		//Elemento que será usado como dropzone
		dropZone: $('#upload'),
		//Função pra caso o upload tenha sucesso
		done: function () {
			Q.information("upload com sucesso.");
		},
		//Função pra caso o upload falhe
		fail: function () {
			Q.alert("Erro ao importar arquivo.");
			}
		}
	});
}
```