# Sugestão inicial para alguns tópicos avançados de negócio:

1. Formatação e validação de campos padrões brasileiro, tanto do lado cliente quando do lado servidor, exemplo: CPF, CNPJ, CEP, Insc. Estadual;

```
    public class XYZForm
    {
        [MaskedEditor(Mask = "99.999.999/9999-99")]
        public String CampoCNPJ { get; set; }

        [MaskedEditor(Mask = "999.999.999-99")]
        public String CampoCPF { get; set; }

        [MaskedEditor(Mask = "99999-999")]
        public String CampoCEP { get; set; }
    }
```

2. Callbacks de criação , exclusão de novos registros após incluir, após atualizar e após excluir, fazendo lançamentos em outras tabelas ou na mesma tabela do formulário;

3. Configuração dos logs de auditorias nas tabelas;

4. Manutenção nos papéis e controle de segurança de telas, botões e menus pelos papéis do sistema de autorização do serenity;

5. Emissão de relatórios sem o padrão PDF / Excel do Serenity, relatórios mais complexos do tipo multi-reports com multiplos layouts;

6. Chamadas de RESTS via post para serviços do tipo CEP, consulta cpf, etc;

7. Redefinição do layout do CRUD com botões laterais ordenados e controlados pelo DEV;

8. Abertura de um Grid em um Popup(painel) de Diálogo;

O macete aqui é extender o Diálogo do TemplateDialog, ele monta a Grid dinâmicamente no getTemplate()

```
namespace MySystem.Public {

  @Serenity.Decorators.registerClass()
  @Serenity.Decorators.maximizable()
  export class ContatosGridDialog extends Serenity.TemplatedDialog<any> {

    private someGrid: ContatosGrid;

    constructor() {
      super();

      this.someGrid = new ContatosGrid(this.byId("SomeGrid"));
      this.dialogTitle = "Contatos do Cliente";
    }

    protected getTemplate() {
      return `<div id="~_Toolbar" class="s-DialogToolbar"></div><div id="~_SomeGrid"></div>`;
    }

    protected getDialogOptions() {
      var opt = super.getDialogOptions();
      opt.buttons = [
        {
          text: Q.text("Dialogs.OkButton"),
          click: () => {
            //var selected = this.checkGrid.selectedItems;
            //if (!selected.length) {
            //  Q.notifyWarning("Please select some products!");
            //  return;
            //}

            if (!this.onSuccess) //  || this.onSuccess(selected))
              this.dialogClose();
          }
        },
        {
          text: Q.text("Dialogs.CancelButton"),
          click: () => {
            this.dialogClose();
          }
        }
      ];
      return opt;
    }

  }
}
```

Quem tiver algum exemplo básico e puder nos auxiliar será bem vindo.
