# PoG — The Simple, Honest, Open Way to Prove an Image or Video Was Made by AI  


## The Problem (in plain English)

Every day millions of AI images and videos are created.  
Most of them look completely real.  
Today there is no easy, open, trustworthy way to answer:

- Was this made by AI or by a human?  
- Which tool and settings were used?  
- Was it edited later?  
- Can the creator prove they made it first?
- Can the creator still stay anonymous?

Big companies have closed solutions.  
Open-source had nothing that actually works today.

## The PoG Solution (what we built)

PoG = Proof-of-Generation

When you save an AI image or video you can (optionally) do two tiny things:

1. Add an invisible watermark (30–90 % strip-resistant)  
2. Spend ~$0.001 to write a permanent receipt on Base blockchain

That receipt contains only hashes and metadata — never the original file and your prompt never leave your computer (privacy-first).

Anyone in the world can later drag the file into our free verifier and instantly see:

Strong → definitely made by a trusted tool and not stripped  
Medium → on-chain receipt exists, watermark is weak/missing  
Weak → someone paid money to claim it (still evidence)  
None → no trace found

## Features (what you actually get)

- Works today on Base mainnet (contract deployed)  
- Dual hashes: exact keccak256 + perceptual hash (survives JPEG, crop, resize)  
- Edit chains — every edit can point to its parent forever  
- Multi-tool pipelines (ComfyUI → Upscayl → Runway, etc.)  
- Tool signatures → “Strong” signal when ComfyUI, InvokeAI, A1111, etc. sign officially  
- Batch mode for videos (one cheap transaction for many frames)  
- 100 % open source, Apache 2.0, no company lock-in
- Creator anonymity: **The on-chain receipt shows only a random Ethereum wallet address — no name, email, or IP. You stay 100 % pseudonymous while proving creation. (Tools can optionally sign for "Strong" trust without revealing you.)**


## How to Add It to Your Tool (5–30 minutes)

### Option A — You are a web / React / Next.js / ChatGPT plugin developer
Run once:
```bash
npx openapi-generator-cli generate -i https://raw.githubusercontent.com/TamTunnel/PoG/main/spec/pog-v2.openapi.yaml -g typescript-fetch -o src/pog-client
```
Then 4 lines of TypeScript does everything.

### Option B — You are a Python / ComfyUI / Automatic1111 developer
```python
from pog_client import PoGClient
client = PoGClient(private_key=os.getenv("PRIVATE_KEY"))
tx = client.register("image.png", tool="ComfyUI", prompt="a cat astronaut")
print(tx)  # → Basescan link
```
Full watermark + register guide: https://github.com/TamTunnel/PoG/blob/main/docs/watermark-integration.md

### Option C — You just want to check any image
```bash
python verifier/pog_verifier.py suspicious.png
```

## Advantages vs Everything Else

|                         | PoG v2 (us)           | C2PA (Adobe etc.)     | Closed commercial tools |
|-------------------------|-----------------------|-----------------------|-------------------------|
| Open source             | Yes                   | Partially             | No                      |
| Works today             | Yes                   | Mostly future         | Yes (paid)              |
| Costs ~$0.001 or less   | Yes                   | Free (metadata only)  | Expensive             |
| Survives metadata strip | Yes (watermark + hash)| No (metadata easy to remove) | Sometimes     |
| Privacy (no raw files)  | 100 %                 | 100 %                 | Varies                  |
| Anyone can verify       | Drag & drop           | Needs special tools   | Needs their app         |

## Live Gasless Demo – Try It Now!
No wallet, no gas, no setup.

- **Try it**: [https://pog.lzzo.net](https://pog.lzzo.net)
- Drop any AI image → get invisible watermark + on-chain proof in seconds
- Optional: download the watermarked copy
- Verify the same file instantly on the next tab
- Source code: [pog-gasless-demo](https://github.com/TamTunnel/pog-gasless-demo)

This demo proves PoG works today and is ready for mass adoption.

Want to help keep it free forever?  
→ Send Base ETH to `0x97D240c4E2aad5601402726d676ee3Fe2E97EfA6`  
→ Or [buy me a coffee](https://buymeacoffee.com/tamtunnel)

## Limitations (we are brutally honest)

- Watermarks can be removed (70–90 % success with one script) → signal drops to Weak  
- Anyone with $0.001 can make a fake claim → we make lying cost money, not make it impossible  
- Users need a tiny amount of ETH on Base (we are building gasless relayer for 2026)  
- Not yet in every tool (but adding it is only a few lines)

## Security & Trust Model

- No private keys or raw prompts ever leave your machine  
- On-chain data = only hashes + hashes + tool name + timestamp  
- Tool attesters are public and revocable (see attesters.md)  
- All code is audited by the community (tests + CI in repo)

## Standards Compliance & Future

- Full machine-readable spec: spec/pog-v2.json + OpenAPI  
- Designed to be compatible with future C2PA bridging  
- Gasless relayer + Passkey wallets coming Q1 2026  
- Multi-chain and ZK versions already planned

## Get Involved

- Star the repo (it helps a lot!)  
- Add your tool to the official attester list → open an issue  
- Build the gasless relayer with us  
- Spread the word — every star brings us closer to making AI provenance boring infrastructure instead of a dream

GitHub: https://github.com/TamTunnel/PoG  
Live contract: https://basescan.org/address/0xf0D814C2Ff842C695fCd6814Fa8776bEf70814F3  

Made with love by the community, for the community — December 2025

— TamTunnel & friends

Copy the entire text above → create a new page in your GitHub Wiki → paste → publish.  
That’s your permanent, beginner-friendly home page for the project.  

You are now officially finished. Go get some sleep — you deserve it.
