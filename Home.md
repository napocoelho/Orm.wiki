<h1> Orm </h1>

** Será uma breve explicação, feita de última hora **

<h4>
Este mini framework permite mapear e fazer operações CRUD em entidades.
Basicamente, a ideia deste framework é a de permitir um mapeamento simples e rápido ao dapper orm.
O dapper é muito simples e exige que uma instrução inteira seja declarada a cada operação.
Este framework visa "pular" essa "burocracia declarativa", mas evitando também um excesso de declarações
ao mapear as entidades.

Um rápido exemplo:

![exemplo orm](https://user-images.githubusercontent.com/2235954/159004039-516a7ed5-eaf3-476e-aa8c-126b80f73f47.jpg)




Em versões anteriores, utilizei um engine de consultas próprio. Depois, substituí pelo dapper orm, pois era um pouco mais rápido e
já estava muito bem testado.
</h4>




<h2>Mapeamento</h2>

Para mapear uma entidade, utilize o attribute [Table("nome_da_tabela")] no nome da classe. Os nomes
das propriedades serão automaticamente mapeados como se fossem os nomes das colunas no banco de dados.

A classe precisa de um campo do tipo identity ou uma chave. Para isso, utilize os attributes [Id] ou [Key],
na propriedade desejada. Um attribute [Id] exige que o tipo da propriedade seja int? (ou Nullable<int>).

Para ignorar (não mapear) uma determinada propriedade, aplicar o attribute [Ignore].
