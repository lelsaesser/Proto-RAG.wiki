### This page collects references, blog posts or other relevant data regarding research for the embedding model to use.

## MTEP embeddings benchmark leaderboard
https://huggingface.co/spaces/mteb/leaderboard

The model [stella_en_400M_v5](https://huggingface.co/dunzhang/stella_en_400M_v5) is ranked on fourth place on this leaderboard.

Pros:
- very small model size
- memory usage requirement < 2GB
- high embedding dimension supported, although the authors say 1024 is enough (which is good for us)
- due to all of this, this model is a great candidate to self-host and create cheap but reasonably good embeddings with

Cons:
- small input token limit (8192). We need to see if this is sufficient for our needs.

