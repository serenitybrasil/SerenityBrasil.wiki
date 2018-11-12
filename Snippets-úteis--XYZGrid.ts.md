### Mudar o valor padrão do PageSize(Resultados que serão mostrados por busca) e as opções padrão do Dropdown
protected getPagerOptions() {
	let opt = super.getPagerOptions();
        //Valor que estará selecionado por padrão
	opt.rowsPerPage = 10;
        //Valores que irão aparecer para serem selecionados
	opt.rowsPerPageOptions = [10, 25, 50, 100];

	return opt;
}
