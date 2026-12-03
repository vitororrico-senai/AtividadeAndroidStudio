OBJETIVO
Desenvolver um app Android em Java com três telas, comparando duas formas de devolver informação para a tela inicial.

REQUISITOS

Home (MainActivity)
- Deve ter um campo para digitar o nome.
- Deve ter um botão que abre a Second e outro que abre a Third, ambos enviando o nome digitado.
- Deve ter dois textos de resposta: um para o dado vindo da Second e outro para o dado vindo da Third.

Second (SecondActivity), sem launcher
- Deve receber o nome enviado pela Home e exibir uma saudação com ele.
- Deve ter um campo para digitar uma cidade e um botão para enviá-la à Home.
- Deve devolver a cidade abrindo a Home de novo com startActivity, sem usar setResult nem finish.
- A Home deve exibir a cidade recebida no primeiro texto de resposta.

Third (ThirdActivity), com launcher
- Deve receber o nome enviado pela Home e exibir uma saudação com ele.
- Deve ter um campo para digitar uma cor favorita e um botão para devolvê-la.
- Deve devolver a cor com setResult(RESULT_OK, ...) seguido de finish().
- A Home deve abrir a Third por um launcher (registerForActivityResult), declarado como campo da classe.
- A Home deve exibir a cor recebida no segundo texto de resposta.
- Se o usuário sair da Third pelo botão Voltar do sistema, a Home deve tratar o RESULT_CANCELED e exibir "Nenhuma cor escolhida".

Geral
- As três Activities devem estar registradas no AndroidManifest.xml.
- O app não pode fechar sozinho em nenhum dos fluxos.

- #Desenvolvido por Vitor Antenor de Oliveira Orrico
- TURMA: G101662 / Senai
