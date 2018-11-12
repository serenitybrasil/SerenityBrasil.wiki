### Mudar o valor padrão do PageSize(Resultados que serão mostrados por busca) e as opções padrão do Dropdown
```
protected getPagerOptions() {
	let opt = super.getPagerOptions();
	//Define o valor padrão quando o grid for aberto
	opt.rowsPerPage = 10;
	//Define quais opções serão disponíveis
	opt.rowsPerPageOptions = [10, 25, 50, 100];
	return opt;
}