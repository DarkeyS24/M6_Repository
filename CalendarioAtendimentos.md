# 📅 Sistema de Calendário de Atendimentos

Este documento descreve a implementação de um calendário dinâmico para
exibir e gerenciar os atendimentos de idosos e cuidadores em uma
aplicação **.NET MAUI**.

------------------------------------------------------------------------

## 📌 Estrutura do Projeto

### 1. `MeusAtendimentosPage`

-   Exibe o calendário com os agendamentos do **idoso logado**.
-   Permite aplicar filtros por **procedimento** e **cuidador**.
-   Possibilita visualizar detalhes e realizar ações sobre os
    atendimentos.

**Principais Funcionalidades:** - Atualização dinâmica do calendário
conforme o mês e filtros selecionados. - Exibição dos atendimentos do
dia ao clicar em uma data. - Cancelamento e avaliação de atendimentos.

------------------------------------------------------------------------

### 2. `DiaCalendario` (Model)

Classe que representa um dia no calendário.

``` csharp
public class DiaCalendario
{
    public DateTime Data { get; set; }
    public bool EhDoMesAtual { get; set; }
    public bool TemAtendimento { get; set; }
    public TipoData TipoData { get; set; }
    public string Numero => Data.Day.ToString();
    public Color CorFundo { get; set; } = Colors.Transparent;
    public Color CorTexto { get; set; } = Colors.Black;
}
```

#### Enum `TipoData`

``` csharp
public enum TipoData
{
    Passada,
    Atual,
    Futura
}
```

------------------------------------------------------------------------

### 3. `PacientesDoDiaModal`

-   Modal exibido ao clicar em um dia no calendário do cuidador.
-   Mostra os pacientes com atendimento marcado naquele dia.
-   Utiliza **CarouselView** para navegação entre pacientes.

**Funcionalidades:** - Carregar pacientes de um dia específico. - Exibir
mensagem quando não houver pacientes.

------------------------------------------------------------------------

### 4. `CalendarioAtendimentosPage`

Página de gerenciamento de atendimentos do **cuidador**.

**Principais Funcionalidades:** - Exibe um calendário dinâmico com os
atendimentos de seus pacientes. - Permite selecionar um paciente para
filtrar atendimentos. - Ao clicar em um dia, abre o modal
`PacientesDoDiaModal` com os pacientes agendados.

------------------------------------------------------------------------

## 🎨 Lógica de Cores no Calendário

-   **Verde (#4CAF50):** Atendimento passado.
-   **Laranja (#FF9800):** Atendimento no dia atual.
-   **Azul (#2196F3):** Atendimento futuro.
-   **Cinza:** Dias fora do mês atual.
-   **Preto:** Texto de dias do mês atual sem atendimento.

------------------------------------------------------------------------

## 🔑 Funcionalidades Gerais

-   Navegação entre meses anteriores e posteriores.
-   Filtros por **procedimento** e **cuidador** (idoso).
-   Seleção de **paciente** (cuidador).
-   Cancelamento de atendimentos.
-   Avaliação de atendimentos (nota + comentário).

------------------------------------------------------------------------

## 🚀 Melhorias Sugeridas

1.  **Reutilização de código:** Extrair a lógica repetida de criação do
    calendário para um componente reutilizável.
2.  **MVVM:** Migrar a lógica de negócios para `ViewModel`, mantendo a
    `View` mais limpa.
3.  **Performance:** Utilizar `CollectionView` ou `DataTemplate` para
    renderizar os dias em vez de criar `Frame` manualmente.
4.  **Acessibilidade:** Adicionar suporte para leitores de tela nos dias
    do calendário.
5.  **Internacionalização:** Suporte para diferentes idiomas e
    formatações de data.
6.  **Design Responsivo:** Ajustar o tamanho das células do calendário
    conforme a tela (tablet, celular).

------------------------------------------------------------------------

## 📂 Estrutura Resumida

-   **Models**
    -   `DiaCalendario.cs`
    -   `TipoData.cs`
-   **Views**
    -   `MeusAtendimentosPage.xaml.cs`
    -   `CalendarioAtendimentosPage.xaml.cs`
    -   `PacientesDoDiaModal.xaml.cs`
-   **Services**
    -   `AtendimentoService.cs`
    -   `AuthenticationService.cs`

------------------------------------------------------------------------

## ✅ Conclusão

Este sistema oferece uma maneira dinâmica e visualmente intuitiva para
idosos e cuidadores acompanharem seus atendimentos.\
Seguindo as melhorias propostas, pode-se alcançar uma solução mais
**performática, escalável e de fácil manutenção**.
