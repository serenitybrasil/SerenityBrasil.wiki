### Modificar o título:

`protected updateTitle(): void {`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`this.dialogTitle = "Novo Título"`<br/>
`}`

### Esconder Botões (Nesse exemplo, está removendo o botão de "Aplicar alterações")
`protected updateInterface() {`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`super.updateInterface();`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`this.applyChangesButton.hide();`<br/>
`}`