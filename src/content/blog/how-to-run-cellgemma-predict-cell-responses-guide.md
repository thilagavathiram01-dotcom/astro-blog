---
title: "How to Run CellGemma for Cell Response Predictions"
description: "Step-by-step guide to CellGemma, Google's open Apache 2.0 model that predicts human cell responses to drugs and treatments on a single GPU."
pubDate: 2026-12-31T18:00:00
heroImage: "https://images.unsplash.com/photo-1637929476734-bd7f5f78e40a?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai", "tutorials", "how-to", "google", "developer"]
noindex: false
---

Researchers spend years and large budgets testing drugs on cells. CellGemma changes that calculation. Google DeepMind released this open model on 1 December 2026. It predicts how human cells change gene activity after a drug, cytokine, CRISPR edit, or clinical treatment. The model runs on a single modern workstation GPU.

Built on the Gemma 4 E4B architecture, CellGemma was trained on more than 564 million cell states. It focuses on residual changes—the genes that move up or down beyond the dataset average. That design lets it beat simple statistical baselines across every evaluation split in the official benchmarks. The weights are released under Apache 2.0, so labs can run screens privately without cloud bills.

This guide shows how to access and run CellGemma today. You will start with the no-code demos, then move to local inference if you have a GPU.

## What CellGemma Predicts

CellGemma accepts a baseline cell state and a perturbation. It returns a ranked list of genes that rise or fall relative to the expected average response. The model covers four intervention types:

- Small-molecule drugs (chemical medicines)
- Cytokines (immune signaling proteins)
- CRISPR genetic perturbations
- Real-world patient treatments drawn from tumor datasets

It can also model combinations of genetic changes. That helps researchers explore backup pathways cancer cells use to survive treatment. The output is compact: only the genes that shift, not thousands of unchanged background genes.

In one published collaboration, the model screened nearly 20,000 genes and 15,000 drugs virtually. It prioritized compounds that raised GPNMB expression on thyroid cancer cells. Lab tests later confirmed that those drugs let GPNMB-targeted CAR T cells clear tumors that the immune cells alone could not kill. The wet-lab verification took days after the virtual screen finished in about a week.

![Laboratory workbench with microscope and equipment](https://images.unsplash.com/photo-1602052577122-f73b9710adba?auto=format&fit=crop&w=800&q=80)

## Access Options: Browser, Colab, or Local GPU

Google lists three immediate entry points. No account setup is required for the public demos.

1. **Google AI Studio CellGemma applet** — Open the bundled CellGemma Studio app in AI Studio. Paste a cell description and a drug or gene target. The interface runs the model in the browser and returns the gene list.
2. **Hugging Face Space** — Visit the official google/cellgemma Space. It offers a simple form for the same inputs. Results appear in seconds for supported cell lines and perturbations.
3. **Google Colab notebook** — The inference notebook on gemma.ai loads the model and runs example prompts. Free Colab tiers can handle smaller demos; a GPU runtime speeds larger batches.

For production-scale screens, download the weights from the Hugging Face model card (google/cellgemma-e4b). Full bfloat16 inference needs roughly 18 GB of VRAM. On a 16 GB T4 or similar card you can load the model in 4-bit with bitsandbytes. Sampling temperature is set to 0.7 by default, so gene rankings vary slightly across runs. The recommended max new tokens is 8192 to match the published benchmarks.

## Step-by-Step: Run a First Prediction

Start with the AI Studio or Hugging Face demo so you see the output format before writing code.

1. Open the CellGemma Studio link from the official blog post or the Hugging Face Space.
2. Select or paste a baseline cell. The prompt encodes the top expressed genes as a “cell sentence.”
3. Choose a perturbation. For a drug, supply the name or SMILES string. For a gene knockdown, name the target gene.
4. Submit the request. The model returns a short list of genes tagged as up- or down-regulated relative to the mean response.
5. Compare the list against known biology or a control run. Repeat with a second cell line if the interface allows it.

If you move to Colab or local code, keep the prompt structure fixed. The documentation notes that rewording the system instructions or adding extra thinking tokens can degrade accuracy. Pass the baseline expression and the perturbation description exactly as the examples show.

For API or Model Garden deployments on Google Cloud, the model is available under the publishers/hf-google path. You can one-click deploy an endpoint or call the prediction route with a JSON body that contains the formatted prompt.

![Scientist examining samples under a microscope in a research lab](https://images.unsplash.com/photo-1707944745900-ae9f750f2c69?auto=format&fit=crop&w=800&q=80)

## Practical Tips for Useful Screens

- Run the same perturbation on two or three cell lines before trusting a hit. Context changes the response.
- Treat the gene list as a ranking, not a quantitative measurement. Follow the top candidates with wet-lab assays.
- Use 4-bit loading only when VRAM is tight. Full precision is preferred when the card has headroom.
- Check the model card for the exact evaluation splits. The paper reports Pearson correlation on residual gene activity across 32 held-out tests.
- Combine genetic and chemical screens the way the CAR T example did. The model can prioritize compounds that push a specific surface marker.

CellGemma is not a replacement for experiments. It is a filter that reduces the number of compounds that reach the bench. Because it runs locally, academic labs and smaller biotech teams can keep data private.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/OMJP67YRNXc"
    title="CellGemma: Simulating how cells respond to drugs"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Next Steps and Related Resources

Download the weights, open the Colab notebook, and test a perturbation you already understand. Compare the predicted residual genes against published literature for that cell type. Once the pipeline is stable, expand to a larger virtual library.

For broader Google AI productivity patterns that complement research workflows, see our guide to [Google’s 70 AI tips of 2026](/blog/70-google-ai-tips-prompts-2026-practical-guide/).

## Sources

- Google DeepMind blog: CellGemma: Predicting cell responses to help accelerate cancer research (1 December 2026) — https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/
- Hugging Face model card: google/cellgemma-e4b
- Official inference notebook and AI Studio applet links from the announcement
- Model card benchmarks and architecture details published with the release
