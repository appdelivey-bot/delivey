# Design do Aplicativo Rápido - Delivery Inteligente

## Conceito Central

O **Rápido** é um aplicativo de delivery que combina os melhores elementos das marcas líderes de mercado: identidade visual forte e memorável, foco em velocidade, tecnologia avançada e experiência do usuário excepcional. O app será local-first, sem necessidade de autenticação ou backend para funcionalidade básica, focando em demonstrar os princípios de design e UX que fazem apps de delivery terem sucesso.

## Identidade Visual

### Paleta de Cores
- **Cor Principal**: Roxo vibrante (#7C3AED) - diferenciação dos concorrentes que usam vermelho/laranja/verde
- **Cor Secundária**: Amarelo energia (#FBBF24) - velocidade, otimismo
- **Background**: Branco (#FFFFFF) / Cinza escuro (#151718) no modo escuro
- **Texto**: Cinza muito escuro (#11181C) / Branco suave (#ECEDEE)

### Justificativa da Escolha
O roxo vibrante se destaca em um mercado dominado por vermelho (iFood, DoorDash), verde (Uber Eats) e laranja (Rappi). Transmite modernidade, inovação e sofisticação, enquanto o amarelo adiciona energia e velocidade.

## Arquitetura de Telas

### 1. **Home Screen** (Tela Principal)
**Conteúdo:**
- Header com logo "Rápido" e ícone de localização
- Campo de busca proeminente "O que você está procurando?"
- Categorias horizontais em scroll (Restaurantes, Mercado, Farmácia, Pet, Bebidas)
- Seção "Entrega Rápida" com cards de restaurantes próximos
- Seção "Promoções" com banners deslizantes
- Lista vertical de restaurantes com foto, nome, avaliação, tempo de entrega e taxa

**Funcionalidade:**
- Busca filtra restaurantes em tempo real
- Categorias filtram por tipo de estabelecimento
- Tap em restaurante navega para tela de detalhes
- Pull-to-refresh para atualizar lista

### 2. **Restaurant Detail Screen** (Detalhes do Restaurante)
**Conteúdo:**
- Hero image do restaurante (topo)
- Nome, avaliação (estrelas), tempo de entrega estimado, taxa de entrega
- Tabs: "Cardápio", "Informações", "Avaliações"
- Lista de categorias de produtos (Entradas, Pratos Principais, Bebidas, Sobremesas)
- Cards de produtos com foto, nome, descrição curta e preço
- Botão flutuante "Ver Carrinho" (quando há itens)

**Funcionalidade:**
- Scroll vertical com header que colapsa
- Tap em produto abre modal de adição ao carrinho
- Botão + / - para quantidade
- Campo de observações

### 3. **Cart Screen** (Carrinho)
**Conteúdo:**
- Lista de itens com foto, nome, quantidade, preço unitário e total
- Botão para adicionar mais itens
- Campo de cupom de desconto
- Resumo: Subtotal, Taxa de entrega, Desconto, Total
- Botão "Finalizar Pedido"

**Funcionalidade:**
- Swipe para remover item
- Botões + / - para ajustar quantidade
- Aplicar cupom (simulado)
- Navega para tela de checkout

### 4. **Checkout Screen** (Finalização)
**Conteúdo:**
- Endereço de entrega (com ícone de editar)
- Método de pagamento (cartão, dinheiro, pix)
- Tempo estimado de entrega
- Resumo do pedido
- Botão "Confirmar Pedido"

**Funcionalidade:**
- Selecionar endereço salvo ou adicionar novo
- Selecionar forma de pagamento
- Confirmar pedido (simulado) e navegar para tela de rastreamento

### 5. **Order Tracking Screen** (Rastreamento)
**Conteúdo:**
- Mapa estilizado mostrando localização do entregador (animado)
- Timeline de status: Pedido confirmado → Preparando → Saiu para entrega → Entregue
- Card do entregador com foto, nome e avaliação
- Tempo estimado restante (countdown)
- Botões: "Ligar para entregador", "Chat"

**Funcionalidade:**
- Animação do marcador do entregador se movendo
- Atualização de status em tempo real (simulado)
- Botão de chat abre modal de mensagens (simulado)

### 6. **Profile Screen** (Perfil)
**Conteúdo:**
- Avatar e nome do usuário
- Seção "Meus Pedidos" com histórico
- Seção "Endereços Salvos"
- Seção "Formas de Pagamento"
- Seção "Configurações" (Notificações, Idioma, Tema)
- Botão "Ajuda e Suporte"

**Funcionalidade:**
- Lista de pedidos anteriores (tap para ver detalhes)
- Adicionar/editar/remover endereços
- Gerenciar cartões salvos
- Toggle para notificações e tema claro/escuro

## Fluxos de Usuário Principais

### Fluxo 1: Fazer um Pedido
1. Usuário abre app → Home Screen
2. Busca ou navega por categorias
3. Seleciona restaurante → Restaurant Detail Screen
4. Adiciona itens ao carrinho
5. Toca em "Ver Carrinho" → Cart Screen
6. Revisa pedido e toca "Finalizar Pedido" → Checkout Screen
7. Confirma endereço e pagamento
8. Toca "Confirmar Pedido" → Order Tracking Screen
9. Acompanha entrega em tempo real

### Fluxo 2: Rastrear Pedido Ativo
1. Usuário abre app com pedido em andamento
2. App mostra banner na Home com status
3. Tap no banner → Order Tracking Screen
4. Visualiza mapa e timeline de status

### Fluxo 3: Ver Histórico de Pedidos
1. Usuário navega para Profile Screen (tab bar)
2. Toca em "Meus Pedidos"
3. Vê lista de pedidos anteriores
4. Tap em pedido → Tela de detalhes do pedido
5. Opção "Pedir Novamente"

## Princípios de Design (Baseados na Pesquisa)

### 1. Velocidade Visual
- Animações rápidas (80-250ms)
- Feedback imediato em todas as ações
- Skeleton screens durante carregamento
- Imagens otimizadas e lazy loading

### 2. Identidade Forte
- Logo sempre visível
- Cores consistentes em todos os elementos
- Ícones customizados no estilo da marca
- Tipografia única e legível

### 3. Confiança e Clareza
- Informações de entrega sempre visíveis (tempo, taxa)
- Avaliações e reviews proeminentes
- Preços claros sem surpresas
- Status do pedido sempre acessível

### 4. Simplicidade
- Máximo de 3 taps para qualquer ação principal
- Formulários mínimos
- Defaults inteligentes
- Navegação intuitiva

## Elementos Visuais Únicos

### Ícone do App
- Raio estilizado em roxo sobre fundo amarelo (representando velocidade)
- Forma circular para melhor adaptação em diferentes plataformas

### Ilustrações
- Estilo flat design moderno
- Paleta de cores da marca
- Uso em estados vazios e onboarding

### Animações
- Raio que percorre a tela ao confirmar pedido
- Marcador do entregador com pulsação no mapa
- Confetes ao avaliar pedido com 5 estrelas
- Transições suaves entre telas

## Dados Simulados

Como o app é local-first para demonstração, usaremos:
- Lista fixa de 15-20 restaurantes com dados realistas
- Categorias de produtos pré-definidas
- Imagens de placeholder ou URLs de imagens públicas
- Geração de tempo de entrega aleatório (15-45min)
- Simulação de progresso de pedido com timers

## Acessibilidade

- Contraste mínimo WCAG AA em todos os textos
- Tamanhos de fonte escaláveis
- Áreas de toque mínimas de 44x44pt
- Labels descritivos para screen readers
- Suporte a modo escuro nativo
