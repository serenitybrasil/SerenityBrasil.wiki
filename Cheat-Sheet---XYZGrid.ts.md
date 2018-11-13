### Mudar o valor padrão do PageSize(Resultados que serão mostrados por busca) e as opções padrão do Dropdown
```
protected getViewOptions() {
	let opt = super.getViewOptions();
	//Define o valor padrão selecionado no dropdown de resultados
	opt.rowsPerPage = 10;
	return opt;
}

protected getPagerOptions() {
	let opt = super.getPagerOptions();
	//Define os valores que aparecerão no dropdown de resultados
	opt.rowsPerPageOptions = [10, 25, 50, 100];
	return opt;
}
```

### Remove o QuickSearch
```
protected createQuickSearchInput(): void {
	return null;
}
```
