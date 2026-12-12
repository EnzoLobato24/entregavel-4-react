# Reflexão

**O que acontece se omitirmos o array de dependências do `useEffect`?**

O efeito roda depois de toda renderização do componente. Se o efeito mudar um estado, isso causa uma nova renderização, e o efeito roda de novo, podendo virar um loop infinito.

**Como funciona o fluxo de dados no lifting state up?**

O estado fica no componente pai e desce para os filhos por props. Quando um filho precisa mudar o estado, ele chama uma função que recebeu do pai. Assim os dados descem e os eventos sobem, e todos os filhos usam o mesmo estado.
