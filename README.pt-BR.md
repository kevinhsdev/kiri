<div align="center">

[English](README.md) · **🌐 Português (BR)**

<img src="assets/logo.svg" alt="Kiri" width="96">

# Kiri

**Renomeie e arquive PDFs de prontuários em segundos, direto no navegador.**<br>
Sem instalação, sem servidor e sem enviar nenhum arquivo para a internet.

[![Licença: MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green.svg)](LICENSE)
![Status](https://img.shields.io/badge/status-em%20uso-success)
![Sem build](https://img.shields.io/badge/build-nenhum-lightgrey)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?logo=javascript&logoColor=black)
![PWA](https://img.shields.io/badge/PWA-instal%C3%A1vel-5A0FC8)

**[Abrir o Kiri](https://kevinhsdev.github.io/kiri/)** · [Reportar problema](https://github.com/kevinhsdev/kiri/issues) · [Como contribuir](#contribuindo)

</div>

---

## Sobre o projeto

Organizar a documentação de alunos dá trabalho: abrir cada PDF escaneado, descobrir que documento é, digitar um nome no padrão da instituição, achar a pasta do aluno e salvar. Em época de matrícula, são centenas de arquivos.

O **Kiri** (antigo *PDF Renamer v2*) faz esse fluxo em três passos: **arrastar os PDFs, confirmar a sugestão e salvar**. Ele lê o texto do documento, identifica o tipo, sugere o nome padronizado e grava o arquivo direto na pasta certa do computador.

Foi criado durante o trabalho como Jovem Aprendiz no **Instituto Educacional Luterano**, onde é usado no dia a dia pela secretaria e pelo financeiro, e liberado como código aberto para que outras instituições possam usar e adaptar.

## Funcionalidades

**Classificação**
- Leitura do texto do PDF e **sugestão automática do tipo** por palavras-chave (formulário de matrícula, ficha médica, contrato, declaração de escolaridade, capa do financeiro e outros).
- **OCR em português** para documentos escaneados sem texto pesquisável (Tesseract.js).
- **Dicionário de palavras-chave editável** pela própria interface, e criação de novos tipos de documento.
- **Perfis por setor** (Secretaria e Financeiro), cada um com seus tipos.

**Arquivamento**
- **Salvamento direto na pasta do aluno**, com o nome padronizado e o ano inserido automaticamente.
- **Sugestão da pasta** a partir do nome do aluno lido no documento.
- **Modo lote:** aplicar as sugestões de todos os arquivos de uma vez.
- Tratamento de **arquivos duplicados** (substituir, salvar com numeração, como "nome (2)", ou cancelar).
- Lembra a última pasta de destino.
- **Exportação do histórico** de renomeações em CSV.

**Produtividade**
- Importação de vários PDFs, com **arrastar e soltar**, barra de progresso da fila e busca nos arquivos carregados.
- Visualizador integrado, com navegação por página, zoom e rotação.
- Operação **100% pelo teclado**.
- Tema claro e escuro (acompanha o sistema), e instalável como aplicativo (PWA).

### Atalhos de teclado

| Ação | Tecla |
|---|---|
| Salvar e avançar | `Enter` |
| Próximo arquivo | `Tab` |
| Arquivo anterior / próximo | `Ctrl` + `↑` `↓` |
| Página anterior / próxima | `←` `→` |
| Girar a página | `R` |
| Aumentar / diminuir o zoom | `+` `−` |
| Abrir a lista de atalhos | `?` |
| Fechar painéis | `Esc` |

## Privacidade

Prontuários têm dados pessoais, muitos de menores de idade, então o Kiri foi feito para que **nada saia do computador**:

- Os PDFs são lidos e gravados **localmente**, pelo navegador. Não existe servidor nem envio de arquivos.
- As preferências ficam no próprio navegador (`localStorage` e `IndexedDB`).
- A internet é usada só para carregar as bibliotecas PDF.js e Tesseract.js (e o modelo de idioma do OCR) a partir de um CDN, além das fontes da interface pelo Google Fonts. Nenhum conteúdo dos documentos é enviado.

## Como usar

### Online

Acesse **https://kevinhsdev.github.io/kiri/** no Chrome ou no Edge.

1. Clique em **Escolher pasta…** e selecione a pasta de destino (por exemplo, a do aluno).
2. Arraste os PDFs para a janela.
3. Confira o tipo sugerido e o nome do arquivo.
4. Aperte `Enter` para salvar e passar ao próximo.

### Localmente

```bash
git clone https://github.com/kevinhsdev/kiri.git
cd kiri

# o navegador bloqueia parte das APIs em file://, então use um servidor local
python3 -m http.server 8000
# abra http://localhost:8000
```

Não há `npm install` nem etapa de build: é HTML, CSS e JavaScript puro.

### Compatibilidade

| Navegador | Gravação direta na pasta | Observação |
|---|---|---|
| Chrome / Edge | Sim | Recomendado (File System Access API) |
| Firefox / Safari | Não | Funciona, mas o arquivo é baixado em vez de gravado na pasta |

## Como funciona

1. O **PDF.js** abre o arquivo e extrai o texto de cada página.
2. O texto é normalizado e pontuado contra as palavras-chave de cada tipo. Acima de um limite mínimo, o tipo vira sugestão.
3. Sem texto (arquivo escaneado), o Kiri avisa e oferece **OCR** ou classificação manual.
4. O nome final é montado a partir do tipo e do ano, com caracteres inválidos do Windows removidos.
5. A **File System Access API** grava o arquivo na pasta escolhida. O handle da pasta fica guardado no **IndexedDB** para a próxima sessão.

## Estrutura

```
kiri/
├── index.html              # estrutura da interface
├── css/style.css           # tema, layout e componentes
├── js/script.js            # classificador, OCR, viewer, File System Access
├── assets/                 # logo, ícone e ícones do PWA
├── manifest.webmanifest    # instalação como aplicativo
├── PRODUCT.md              # contexto, público e direção de design
└── LICENSE
```

## Personalizando para a sua instituição

Os tipos de documento e as regras de classificação ficam no começo do `js/script.js` (`PRESET_TYPES` e `CLASSIFY_RULES`). Para o uso diário, o **dicionário de palavras-chave** pode ser editado direto na interface, sem mexer no código.

## Roadmap

- [x] OCR para documentos escaneados
- [x] Sugestão de pasta pelo nome lido no documento
- [x] Modo lote
- [x] Perfis de tipos por setor
- [x] Dicionário de palavras-chave editável
- [ ] Capturas de tela e GIF de demonstração
- [ ] Funcionar offline (service worker e bibliotecas locais)
- [ ] Testes automatizados do classificador
- [ ] Exportar e importar o dicionário e os tipos
- [ ] Interface traduzida

## Contribuindo

Contribuições são bem-vindas: novos tipos e palavras-chave, melhorias no classificador, acessibilidade e testes.

1. Faça um fork e crie uma branch (`git checkout -b minha-melhoria`).
2. Faça a alteração e teste no Chrome ou no Edge.
3. Abra um Pull Request descrevendo o que mudou e como testar.

Ao abrir issues, **não anexe PDFs reais nem dados de alunos**.

## Licença

Distribuído sob a licença **MIT**. Veja [`LICENSE`](LICENSE).

## Autor

**Kevin Henrique Silva**, estudante de Engenharia de Software (UMC).

[GitHub](https://github.com/kevinhsdev) · [LinkedIn](https://linkedin.com/in/kevinhs07)
