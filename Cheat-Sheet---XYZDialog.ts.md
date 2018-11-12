### Modificar o título:
```
protected updateTitle(): void {
	this.dialogTitle = "Novo Título"
}
```
### Esconder Botões (Nesse exemplo, está removendo o botão de "Aplicar alterações")
```
protected updateInterface() {
	super.updateInterface();
	this.applyChangesButton.hide();
}
```