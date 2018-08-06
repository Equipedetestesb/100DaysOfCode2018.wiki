Funcionalidade: <nome_funcionalidade>
História do Usuário: <titulo_historia_usuario>
Perfil de Usuário: <informar_perfil>



Critério de Aceitação XX: <descricao_criterio_aceitacao>
Cenário XX: <titulo_cenario>
Passos:
Dado que <cenario_atual>
Quando <acao_usuario>
E <acao_usuario>
Então <comportamento_esperado>


Um exemplo simples seria a Funcionalidade “Vender doces” e o Cenário “Baixa 1
bala do estoque”:
1 . Funcionalidade : Vender doces
2. Para quando uma doce for vendido
3. Eu, como vendedor
4. Desejo decrementar um item no estoque
5. Cenário: Baixa 1 bala do estoque
6. Dado que cliente pede 1 bala
7. E tenho 10 balas em estoque
8. Quando ele compra realiza a compra
9. Então eu fico com 9 balas em estoque
Na primeira linha, a definição da Funcionalidade. Das linhas 2 a 4, o texto é
ignorado, pode conter a história do usuário, valor de negócio ou observações. Na linha 6, se
inicia o Cenário e, por fim, as linhas de 6 a 9 são as descrições das Etapas.


Referência:
modelo-cenc3a1rios-de-teste-formato-bdd-agile-testing.pdf
11 “ Writing Gherkin for unit tests is doable, but it is overkill .”
https://automationpanda.com/2017/10/14/bdd-101-unit-integration-and-end-to-end-tests/
12 Livro Cucumber e RSpec Construa aplicações Ruby com testes e especificações - Casa do Codigo
13 https://github.com/cucumber/cucumber/wiki/Spoken-languages