# 📸 Guia de Testes - Upload de Imagens

## ✅ Funcionalidades Implementadas

### Desktop (Tela > 768px)
- ✅ Upload de imagem da galeria/arquivos
- ✅ Captura de foto via câmera (abre câmera do dispositivo)
- ✅ Validação de tipo de arquivo (apenas imagens)
- ✅ Validação de tamanho (máximo 5MB)
- ✅ Preview da imagem
- ✅ Remover imagem
- ✅ Notificações de sucesso/erro

### Mobile (Tela < 768px)
- ✅ Upload de imagem da galeria
- ✅ Tirar foto com câmera traseira
- ✅ Tirar selfie com câmera frontal
- ✅ Menu de opções em bottom sheet
- ✅ Interface touch-friendly (botões grandes)
- ✅ Validação de tipo de arquivo (apenas imagens)
- ✅ Validação de tamanho (máximo 5MB)
- ✅ Preview da imagem circular
- ✅ Botão de remover imagem
- ✅ Notificações de sucesso/erro

---

## 🖥️ TESTE NO DESKTOP

### Pré-requisitos
1. Acesse: http://localhost:5000
2. Certifique-se de que a largura da janela está **> 768px**
3. Se possível, tenha uma webcam conectada

### Como Testar

#### 1. Adicionar Produto no Desktop
1. Clique no menu lateral em **"Produto"** → **"Listar"**
2. Clique no botão **"+ Adicionar"** (vermelho, canto superior direito)
3. Você verá o formulário de produto

#### 2. Testar Upload de Arquivo
1. Localize a seção **"Foto do Produto"** (lado esquerdo do formulário)
2. Você verá uma área com texto "Nenhuma imagem"
3. Clique no botão **"Selecionar"**
4. Escolha uma imagem do seu computador
5. ✅ **VERIFICAR**: A imagem deve aparecer no preview
6. ✅ **VERIFICAR**: Deve aparecer notificação de sucesso
7. ✅ **VERIFICAR**: Botão X (vermelho) aparece no canto superior direito
8. Clique no X para remover
9. ✅ **VERIFICAR**: Imagem é removida e volta ao estado inicial

#### 3. Testar Câmera (Desktop)
1. Na mesma seção "Foto do Produto"
2. Clique no botão **"Câmera"**
3. ✅ **VERIFICAR**: Navegador pede permissão para acessar câmera
4. Permita o acesso
5. ✅ **VERIFICAR**: Interface da câmera abre
6. Tire uma foto
7. ✅ **VERIFICAR**: Foto aparece no preview
8. ✅ **VERIFICAR**: Notificação de sucesso

#### 4. Testar Validações (Desktop)
1. Tente fazer upload de um arquivo **não-imagem** (ex: .pdf, .txt)
2. ✅ **VERIFICAR**: Mensagem de erro: "Por favor, selecione apenas imagens"
3. Tente fazer upload de uma imagem **> 5MB**
4. ✅ **VERIFICAR**: Mensagem de erro: "Imagem muito grande! Máximo 5MB"

#### 5. Salvar Produto com Imagem (Desktop)
1. Preencha os campos obrigatórios:
   - Descrição
   - Categoria
2. Faça upload de uma imagem
3. Clique em **"Salvar"**
4. ✅ **VERIFICAR**: Produto é salvo com a imagem
5. Volte para a lista de produtos
6. ✅ **VERIFICAR**: O produto aparece na lista com a imagem

---

## 📱 TESTE NO MOBILE

### Pré-requisitos
1. Acesse pelo celular: http://[SEU_IP]:5000
   - OU use DevTools no desktop (F12) → Toggle device toolbar (Ctrl+Shift+M)
2. Certifique-se de que a largura está **< 768px**
3. **IMPORTANTE**: Para testar câmera, use um celular real (DevTools não simula câmera)

### Como Testar

#### 1. Adicionar Produto no Mobile
1. Abra a aplicação no celular
2. Na barra inferior, toque em **"Produtos"** (ícone de pacote)
3. Toque no botão **+** flutuante (FAB, canto inferior direito)
4. Você verá o formulário mobile de produto

#### 2. Testar Menu de Upload
1. No topo do formulário, você verá um círculo cinza (placeholder da imagem)
2. Toque no botão **câmera** (ícone azul no canto inferior direito do círculo)
3. ✅ **VERIFICAR**: Um menu desliza de baixo (bottom sheet)
4. ✅ **VERIFICAR**: Você vê 3 opções:
   - "Tirar Foto (Câmera Traseira)"
   - "Tirar Selfie (Câmera Frontal)"
   - "Escolher da Galeria"

#### 3. Testar Câmera Traseira
1. No menu, toque em **"Tirar Foto (Câmera Traseira)"**
2. ✅ **VERIFICAR**: Câmera traseira do celular abre
3. Tire uma foto
4. ✅ **VERIFICAR**: Foto aparece no círculo
5. ✅ **VERIFICAR**: Notificação verde: "Imagem carregada com sucesso!"
6. ✅ **VERIFICAR**: Botão X vermelho aparece no canto superior direito

#### 4. Testar Câmera Frontal (Selfie)
1. Remova a imagem anterior (toque no X)
2. Toque novamente no botão de câmera
3. Escolha **"Tirar Selfie (Câmera Frontal)"**
4. ✅ **VERIFICAR**: Câmera frontal do celular abre
5. Tire uma selfie
6. ✅ **VERIFICAR**: Selfie aparece no círculo
7. ✅ **VERIFICAR**: Notificação de sucesso

#### 5. Testar Galeria
1. Remova a imagem (toque no X)
2. Toque no botão de câmera
3. Escolha **"Escolher da Galeria"**
4. ✅ **VERIFICAR**: Galeria de fotos do celular abre
5. Selecione uma foto
6. ✅ **VERIFICAR**: Foto aparece no círculo
7. ✅ **VERIFICAR**: Notificação de sucesso

#### 6. Testar Remover Imagem
1. Com uma imagem carregada
2. Toque no botão **X** (vermelho, canto superior direito)
3. ✅ **VERIFICAR**: Imagem é removida
4. ✅ **VERIFICAR**: Notificação: "Imagem removida"
5. ✅ **VERIFICAR**: Círculo volta ao estado inicial (cinza com ícone)
6. ✅ **VERIFICAR**: Botão de câmera volta a aparecer

#### 7. Testar Validações (Mobile)
1. **NOTA**: Para testar validação de tipo, você precisaria tentar selecionar um arquivo não-imagem, mas a maioria dos celulares já filtra isso automaticamente
2. Para testar tamanho:
   - Tente fazer upload de uma foto muito grande (> 5MB)
   - ✅ **VERIFICAR**: Mensagem: "Imagem muito grande! Máximo 5MB"

#### 8. Salvar Produto com Imagem (Mobile)
1. Com uma imagem carregada
2. Preencha:
   - Descrição (obrigatório)
   - Código de barras (já vem preenchido)
   - Categoria (obrigatório)
   - Outros campos opcionais
3. Role até o final
4. Toque em **"Salvar Produto"** (botão verde)
5. ✅ **VERIFICAR**: Notificação: "Produto salvo com sucesso!"
6. ✅ **VERIFICAR**: Você volta para a lista
7. ✅ **VERIFICAR**: O produto aparece na lista com a imagem

---

## 🔍 TESTES ADICIONAIS

### Teste de Responsividade
1. Comece no desktop (largura > 768px)
2. Abra o formulário de produto
3. Redimensione a janela para < 768px
4. ✅ **VERIFICAR**: Interface muda automaticamente para mobile
5. ✅ **VERIFICAR**: Upload de imagem continua funcionando
6. Redimensione de volta para > 768px
7. ✅ **VERIFICAR**: Interface volta para desktop

### Teste de Múltiplas Imagens
1. Adicione um produto com imagem
2. Salve
3. Adicione outro produto com outra imagem
4. Salve
5. ✅ **VERIFICAR**: Cada produto mantém sua própria imagem
6. ✅ **VERIFICAR**: Imagens não se misturam

### Teste de Edição (Futuro)
**NOTA**: Atualmente só é possível adicionar produtos novos. Quando a funcionalidade de edição for implementada:
1. Abra um produto existente
2. Troque a imagem
3. Salve
4. ✅ **VERIFICAR**: Imagem antiga é substituída

---

## ⚠️ PROBLEMAS CONHECIDOS E LIMITAÇÕES

### Desktop
- ✅ Webcam pode não funcionar se o navegador não tiver permissão
- ✅ Em alguns navegadores, o botão "Câmera" pode abrir seletor de arquivo em vez da webcam
- ✅ Isso é comportamento esperado em browsers que não suportam `capture`

### Mobile
- ✅ **IMPORTANTE**: Teste em dispositivo móvel REAL para câmera funcionar
- ✅ DevTools do navegador simula aparência mas NÃO simula câmera
- ✅ Necessário permitir acesso à câmera quando solicitado
- ✅ Em navegadores antigos, pode não funcionar

### Geral
- ✅ Imagens são convertidas para Base64 (texto)
- ✅ Imagens NÃO são persistidas - ao recarregar a página, produtos são resetados
- ✅ Limite de 5MB por imagem
- ✅ Apenas formatos de imagem são aceitos (JPG, PNG, GIF, WebP, etc.)

---

## 📊 CHECKLIST COMPLETO

### Desktop
- [ ] Upload de arquivo funciona
- [ ] Botão de câmera funciona (se disponível)
- [ ] Preview da imagem aparece
- [ ] Botão de remover funciona
- [ ] Validação de tipo funciona
- [ ] Validação de tamanho funciona
- [ ] Notificações aparecem
- [ ] Produto é salvo com imagem

### Mobile
- [ ] Bottom sheet de opções abre
- [ ] Opção "Câmera Traseira" funciona
- [ ] Opção "Câmera Frontal" funciona
- [ ] Opção "Galeria" funciona
- [ ] Preview circular da imagem aparece
- [ ] Botão de remover funciona
- [ ] Validação de tamanho funciona
- [ ] Notificações aparecem
- [ ] Produto é salvo com imagem
- [ ] Interface é touch-friendly (botões fáceis de tocar)

---

## 🛠️ CÓDIGO TÉCNICO

### Componentes Criados/Modificados

#### 1. `src/components/ui/mobile-image-upload.tsx` (NOVO)
- Componente otimizado para mobile
- 3 opções de upload: câmera traseira, frontal, galeria
- Bottom sheet para seleção
- Validação de arquivo e tamanho
- Conversão para Base64

#### 2. `src/components/Mobile/MobileProductForm.tsx` (MODIFICADO)
- Agora usa MobileImageUpload
- Imagem começa vazia (sem placeholder)
- Integração completa com formulário

#### 3. `src/components/ui/image-upload.tsx` (EXISTENTE)
- Usado no desktop
- Já tinha suporte a câmera e galeria
- Nenhuma modificação necessária

### Atributos HTML Importantes

```html
<!-- Galeria apenas -->
<input type="file" accept="image/*" />

<!-- Câmera traseira (mobile) -->
<input type="file" accept="image/*" capture="environment" />

<!-- Câmera frontal (mobile) -->
<input type="file" accept="image/*" capture="user" />
```

---

## ✅ CONCLUSÃO

Todas as funcionalidades de upload de imagem estão implementadas e prontas para teste:

✅ **Desktop**: Seleção de arquivo + câmera
✅ **Mobile**: Galeria + câmera traseira + câmera frontal
✅ **Validações**: Tipo e tamanho de arquivo
✅ **UX**: Notificações, preview, remover
✅ **Código**: Revisado e aprovado pelo arquiteto

**Próximos passos sugeridos**:
1. Testar exaustivamente conforme checklist acima
2. Reportar qualquer problema encontrado
3. Considerar adicionar funcionalidade de edição de produtos
4. Considerar adicionar persistência de dados (backend/banco)
