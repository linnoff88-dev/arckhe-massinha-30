# Massinha 30

[![Massinha 30](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-massinha-30/guia/index.html)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

Você tem uma ideia de história, mas fazer os personagens, a voz e as cenas combinarem dá trabalho. Massinha 30 é um kit para criar narrativas curtas com aparência de massinha artesanal. Ele organiza o roteiro aprovado, as referências dos personagens, os clipes gerados no Kling, a narração ElevenLabs e as legendas. Serve a criadores que querem repetir o processo em novas histórias. Para produzir, é preciso ter acesso aos serviços de geração; o guia pode ser lido gratuitamente.

## Guia de uso

https://linnoff88-dev.github.io/arckhe-massinha-30/guia/

Abra o projeto no Codex e peça: “Use skills/arckhe-massinha-30/SKILL.md para criar uma nova história de massinha”. Leia [o fluxo completo](https://linnoff88-dev.github.io/arckhe-massinha-30/).

Python 3.10+, FFmpeg/ffprobe com libass, CLI Kling oficial autenticada e ElevenLabs configurado. As imagens são geradas pelo agente com image_gen pela assinatura. A instalação não gera vídeo nem faz chamada paga.

```bash
git clone https://github.com/linnoff88-dev/arckhe-massinha-30.git
cd massinha-30
python3 -m unittest discover -s tests -v
python3 skills/arckhe-massinha-30/scripts/pipeline.py iniciar exemplos/retalhos.json --out runs/retalhos
```

O exemplo espera aprovação explícita do roteiro. `voz` e `kling` só enviam a provedores com `--enviar`. Credenciais no ambiente ou `--env-file`, nunca no repositório. Nenhum modelo de vídeo roda localmente.

## Estado

v1.1.0: demonstração real de 30 segundos produzida com Kling e ElevenLabs; oito testes locais passaram. Cortes de cena e legendas alinhados à voz, arquivos editáveis disponíveis na Release. Fish e Agnes continuam como alternativas sem adaptador neste kit.

A montagem exporta limpo.mp4 e final.mp4 (30s, 720×1280, 30fps, H.264/AAC), além de legendas.srt. O áudio original do Kling é descartado; trilha e efeitos entram como arquivos separados. A verificação técnica não substitui assistir com som.

## Licença

MIT. Não inclui licenças de música, fontes, marcas ou condições dos provedores.

🎬 [Assistir à história](https://linnoff88-dev.github.io/arckhe-massinha-30/guia/#video/) · [MP4](https://github.com/linnoff88-dev/arckhe-massinha-30/releases/download/demo-v1.1.0/massinha-30-retalhos.mp4)
