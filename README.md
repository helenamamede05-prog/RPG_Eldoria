# RPG — A Jornada de Eldoria

## Código Java

[Abrir a classe principal](https://github.com/helenamamede05-prog/RPG_Eldoria/blob/main/src/rpg/test/JogoTest01.java)

[Relatório de QA](https://github.com/helenamamede05-prog/RPG_Eldoria/blob/main/Relatorio_QA.md)

### Classes do projeto

| Arquivo |
| --- |
| [Arma.java](https://github.com/helenamamede05-prog/RPG_Eldoria/blob/main/src/rpg/dominio/Arma.java) |
| [Batalha.java](https://github.com/helenamamede05-prog/RPG_Eldoria/blob/main/src/rpg/dominio/Batalha.java) |
| [CadastroHeroi.java](https://github.com/helenamamede05-prog/RPG_Eldoria/blob/main/src/rpg/dominio/CadastroHeroi.java) |
| [CadastroMonstro.java](https://github.com/helenamamede05-prog/RPG_Eldoria/blob/main/src/rpg/dominio/CadastroMonstro.java) |
| [Fase.java](https://github.com/helenamamede05-prog/RPG_Eldoria/blob/main/src/rpg/dominio/Fase.java) |
| [Heroi.java](https://github.com/helenamamede05-prog/RPG_Eldoria/blob/main/src/rpg/dominio/Heroi.java) |
| [ImpressoraRPG.java](https://github.com/helenamamede05-prog/RPG_Eldoria/blob/main/src/rpg/dominio/ImpressoraRPG.java) |
| [Inventario.java](https://github.com/helenamamede05-prog/RPG_Eldoria/blob/main/src/rpg/dominio/Inventario.java) |
| [Jogo.java](https://github.com/helenamamede05-prog/RPG_Eldoria/blob/main/src/rpg/dominio/Jogo.java) |
| [Loja.java](https://github.com/helenamamede05-prog/RPG_Eldoria/blob/main/src/rpg/dominio/Loja.java) |
| [Monstro.java](https://github.com/helenamamede05-prog/RPG_Eldoria/blob/main/src/rpg/dominio/Monstro.java) |
| [Pocao.java](https://github.com/helenamamede05-prog/RPG_Eldoria/blob/main/src/rpg/dominio/Pocao.java) |

### Programas e testes

| Arquivo |
| --- |
| [ArmaTest01.java](https://github.com/helenamamede05-prog/RPG_Eldoria/blob/main/src/rpg/test/ArmaTest01.java) |
| [BatalhaTest01.java](https://github.com/helenamamede05-prog/RPG_Eldoria/blob/main/src/rpg/test/BatalhaTest01.java) |
| [CadastroHeroiTest01.java](https://github.com/helenamamede05-prog/RPG_Eldoria/blob/main/src/rpg/test/CadastroHeroiTest01.java) |
| [FaseTest01.java](https://github.com/helenamamede05-prog/RPG_Eldoria/blob/main/src/rpg/test/FaseTest01.java) |
| [Fixtures.java](https://github.com/helenamamede05-prog/RPG_Eldoria/blob/main/src/rpg/test/Fixtures.java) |
| [HeroiTest01.java](https://github.com/helenamamede05-prog/RPG_Eldoria/blob/main/src/rpg/test/HeroiTest01.java) |
| [InventarioTest01.java](https://github.com/helenamamede05-prog/RPG_Eldoria/blob/main/src/rpg/test/InventarioTest01.java) |
| [JogoQATest01.java](https://github.com/helenamamede05-prog/RPG_Eldoria/blob/main/src/rpg/test/JogoQATest01.java) |
| [JogoTest01.java](https://github.com/helenamamede05-prog/RPG_Eldoria/blob/main/src/rpg/test/JogoTest01.java) |
| [LojaTest01.java](https://github.com/helenamamede05-prog/RPG_Eldoria/blob/main/src/rpg/test/LojaTest01.java) |
| [MonstroTest01.java](https://github.com/helenamamede05-prog/RPG_Eldoria/blob/main/src/rpg/test/MonstroTest01.java) |
| [NivelTest01.java](https://github.com/helenamamede05-prog/RPG_Eldoria/blob/main/src/rpg/test/NivelTest01.java) |
| [PocaoTest01.java](https://github.com/helenamamede05-prog/RPG_Eldoria/blob/main/src/rpg/test/PocaoTest01.java) |
| [ReferenciaTest01.java](https://github.com/helenamamede05-prog/RPG_Eldoria/blob/main/src/rpg/test/ReferenciaTest01.java) |

## Como executar

Abra o repositório no IntelliJ IDEA, marque `src` como pasta de código-fonte, selecione o JDK 17 ou superior e execute o `main` de [JogoTest01.java](https://github.com/helenamamede05-prog/RPG_Eldoria/blob/main/src/rpg/test/JogoTest01.java).

O herói começa com 100 pontos de vida, 15 de ataque, 5 de defesa, 30 de ouro e duas poções. O jogo passa pela Floresta Sombria, pela Caverna dos Ossos e pelo Castelo das Sombras. Após cada vitória, o jogo distribui ouro e experiência e libera a etapa seguinte.

As classes do jogo ficam em `rpg.dominio`. As demonstrações e verificações executáveis ficam em `rpg.test`. Execute `rpg.test.JogoQATest01` para reproduzir os dez cenários integrados. Os testes de poção, loja, referências, batalha e nível também podem ser executados individualmente.

Os preços e as recompensas foram definidos dentro da margem deixada pelo enunciado. O inventário conta poções em uma pilha, e o jogo interativo vende e usa a Poção Pequena. A Poção Grande é exercitada na classe `PocaoTest01`.
