Assunto traduzido(via google translator) do Issues do Volkan(link para quem tem acesso lá):
https://github.com/volkanceylan/StartSharp/issues/93

1. Lookups are cached on both client side and server side unless you disabled caching server side. 
**[ As pesquisas são armazenadas em cache no lado do cliente e no lado do servidor, a menos que você desative o lado do servidor de armazenamento em cache.]**
When you or an editor first requests a lookup these are steps that happen: 
**[ Quando você ou um editor primeiro solicita uma pesquisa, essas são as etapas que ocorrem:]**

2. Check if the lookup with that key is available in memory (a static dictionary). **[ Verifique se a pesquisa com essa chave está disponível na memória (um dicionário estático).]** The lookup in memory is a special structure containing an array with all records and a dictionary of records by id. **[ A pesquisa na memória é uma estrutura especial que contém uma matriz com todos os registros e um dicionário de registros por id.]**

3. If lookup is already in browser memory, then its just a memory access / dictionary lookup so should be fast. **[ Se a pesquisa já estiver na memória do navegador, ela será apenas uma consulta de acesso à memória / dicionário, portanto, deve ser rápida.]** So, next time you call Q.getLookup("Hub.Case").itemById[caseId] it should be pretty fast. **[ Então, da próxima vez que você chamar Q.getLookup ('Hub.Case'). ItemById [caseId] deve ser bem rápido.]**

4. If lookup is not in memory (first time, or maybe Q.reloadLookup is called) make an ajax request to server. **[ Se a pesquisa não estiver na memória (primeira vez, ou talvez Q.reloadLookup seja chamado), faça uma solicitação de ajax para o servidor.]**

Server ajax calls are cached in browser with a hash of lookup contents so if lookup is not in memory but lookup contents (which is a script file) was loaded from server with same hash before, it is directly loaded from browser cache without even touching server. **[ As chamadas do servidor ajax são armazenadas no navegador com um hash de conteúdo de pesquisa, portanto, se a pesquisa não estiver na memória, mas o conteúdo de pesquisa (que é um arquivo de script) foi carregado do servidor com o mesmo hash antes, ele é carregado diretamente do cache do navegador sem sequer tocar no servidor .]**

5. If lookup script is also not in browser cache, it is requested from server **[ Se o script de pesquisa também não estiver no cache do navegador, ele será solicitado do servidor]**
Server checks if it has a lookup with requested key already in its memory **[ O servidor verifica se tem uma pesquisa com chave solicitada já em sua memória]**

6. If its in server memory cache returns lookup data as a script **[ Se o cache de memória do servidor retornar dados de pesquisa como um script]**

7. If its not in server memory cache, executes a query, fetches results from SQL, converts results to a script, compresses it and caches it in memory cache so that next time it is requested it will be loaded from server memory cache. **[ Se não estiver no cache de memória do servidor, executa uma consulta, obtém resultados do SQL, converte os resultados em um script, compacta-os e armazena em cache no cache de memória para que, da próxima vez que for solicitado, seja carregado do cache de memória do servidor.]**

8. After script is transferred from server to browser, it is executed (javascript) and converted to in memory lookup structure with an array and a dictionary. **[ Depois que o script é transferido do servidor para o navegador, ele é executado (javascript) e convertido em uma estrutura de pesquisa de memória com uma matriz e um dicionário.]**

9. If you are calling Q.getLookup many times in a loop, even if it is minimal overhead, you could cache lookup itself to a local variable and just call itemById inside the loop. **[ Se você estiver chamando Q.getLookup muitas vezes em um loop, mesmo que seja uma sobrecarga mínima, é possível armazenar em cache a própria pesquisa em uma variável local e apenas chamar itemById dentro do loop.]**

var itemById = Q.getLookup("Something").itemById; [ var itemById = Q.getLookup ('Algo'). itemById;] 
for (var ....) itemById[...] [ para (var ....) itemById [...]]

Try to avoid lookups for very large tables (10K+ records) / large number of columns. **[ Tente evitar pesquisas para tabelas muito grandes (10K + registros) / grande número de colunas.]** Also might avoid it for tables that has small number of records but change too often, e.g. every second or so. [** Também pode evitá-lo para tabelas que tenham um pequeno número de registros, mas que sejam alteradas com muita frequência, por exemplo, cada segundo ou mais.]** Of course if change is outside the lookup columns, thats ok. **[ Claro que se a mudança estiver fora das colunas de pesquisa, tudo bem.]**

Check browser console to see amount of data transferred in a lookup. **[ Verifique o console do navegador para ver a quantidade de dados transferidos em uma pesquisa.]** Up to 100K, 200K could be OK, but 1MB+ is usually not. [ Até 100K, 200K pode ser OK, mas 1MB + geralmente não é.]
