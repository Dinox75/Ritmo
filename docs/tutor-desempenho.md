# Tutor em hardware mais limitado

## O que já é possível

- **Estudo sem IA generativa:** sessão, metas, busca local e anotações são
  independentes do modelo. A aula booleana experimental também funciona sem
  pesos, mas só nos exercícios previstos pelo código.
- **Aula guiada com material:** se a busca não encontra um trecho para iniciar
  a aula, o Ritmo responde com orientação sem acionar o modelo. A etapa não
  avança, e o histórico registra o resultado; nenhuma resposta inventada é
  oferecida no lugar da fonte.
- **Inferência local atual:** o catálogo usa llama.cpp Windows CUDA 12.4 com
  contexto de 4.096 tokens. O Qwen3 4B Q4_K_M ocupa 2.497.280.256 bytes no
  disco; o Qwen3 1.7B Q8_0 ocupa 1.834.426.016 bytes, cerca de 27% a menos
  em pesos, mas falhou em um ensaio de obediência a instruções do material.
  Tamanho no disco não é medida de RAM/VRAM, latência ou qualidade.
- **Celular:** a janela do navegador usada em desenvolvimento ainda fala com
  um servidor na própria máquina. A interface estreita não transforma esse
  servidor em app Android nem dá acesso a ele pelo telefone.

## Próxima prova de conceito, antes de anunciar suporte

1. **Windows sem GPU NVIDIA:** baixar separadamente uma build oficial de CPU
   do [llama.cpp](https://github.com/ggml-org/llama.cpp/releases). Fixar versão,
   verificar arquivos com o mesmo rigor do runtime atual e testar em Windows
   sem CUDA. Comparar o mesmo modelo com o tutor atual antes de testar pesos
   menores. Não substituir o instalador nem trocar de modelo
   automaticamente.
2. **Contexto compacto, sob opção:** comparar a mesma pergunta e as mesmas
   fontes com menos histórico antigo (não remover pergunta, estado ativo,
   gabarito verificável ou evidência citável). Medir tokens reais, não
   caracteres; uma resposta que perdeu contexto não conta como otimização.
3. **Celular:** validar primeiro uma jornada sem IA (iniciar, anotar, encerrar
   e revisar estudo). Para tutor generativo, avaliar uma interface responsiva
   ligada a um backend autenticado e explícito, sem expor a API loopback
   nem sincronizar dados pessoais por padrão. Um app Android com inferência
   no aparelho é outra opção experimental: a [compilação Android de
   llama.cpp](https://github.com/ggml-org/llama.cpp/blob/master/docs/android.md)
   não prova que o Ritmo inteiro roda no aparelho.

## Medição reproduzível

- Usar sempre o mesmo conjunto de materiais fictícios e casos em português:
  pergunta direta, continuação dependente de contexto, citação, documento sem
  texto, material com instrução hostil e correção de exercício.
- Registrar CPU, GPU, RAM, SO, modelo/quantização, versão de runtime,
  contexto e threads. Usar [llama-bench](https://github.com/ggml-org/llama.cpp/blob/master/tools/llama-bench/README.md)
  para separar processamento do prompt de geração; registrar mediana e pior
  execução de pelo menos cinco repetições, pico de RAM/VRAM e tempo ponta a
  ponta (partida fria e motor já carregado).
- Comparar validade da resposta, citações conferíveis, transição de etapa e
  casos em que o modelo deve se abster. Guardar separadamente tempo de busca
  local, primeira resposta e tempo total. Se houver aparelho Android real,
  medir bateria e temperatura por uma sessão; emulação mede a interface,
  não a inferência no aparelho.

Nesta etapa, a comparação executada usa o caminho HTTP local com seleção sem
texto e sem pesos instalados: antes retornava indisponibilidade (HTTP 503);
agora registra a orientação (HTTP 201) e não inicia processo de inferência.
Não foram medidos desempenho de modelos, RAM/VRAM ou autonomia de bateria.
