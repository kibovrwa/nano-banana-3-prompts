# Nano Banana 3 prompts

A small, practical collection of prompt patterns for **Nano Banana 3** (`gemini-nano-banana-3`), Google's image generation and editing model released on December 8, 2026. Most patterns follow Google's own prompting templates; the notes explain why each one works.

The full guide with features, free access limits, API code and price per image is at **[nanobanana3.me](https://nanobanana3.me/)**.

## 1. Photorealistic scene

```
A photorealistic [type of shot] of a [subject] in a [setting]. [Description of the light].
Shot from a [camera angle] with a [lens type]. Aspect ratio 16:9.
```

Name the shot, the light and the lens. Nano Banana 3 follows camera language well, and a stated aspect ratio avoids a surprise crop.

## 2. Product shot

```
A high-resolution, studio-lit product photograph of a minimalist ceramic coffee mug in matte black,
on a polished concrete surface. Three-point softbox lighting with soft, diffused highlights.
Slightly elevated 45-degree angle. Sharp focus on the steam rising from the coffee. Square image.
```

Surface, lighting setup and camera angle are the three things that make product shots look deliberate.

## 3. Change one thing, keep the rest

```
Using the provided image of a living room, change only the blue sofa to a vintage brown leather
chesterfield sofa. Keep the rest of the room, including the pillows and the lighting, unchanged.
```

Nano Banana 3 can isolate a single object. The "change only ... keep ... unchanged" pair is what keeps the edit local.

## 4. Transparent asset

```
A brass steampunk compass game icon with crisp silhouette edges, zero white outline,
zero outer glow, and zero drop shadow.
```

Set the background to transparent with PNG output in the API (v1beta). Do not mention checkerboards or white backgrounds in the prompt.

## 5. Text inside an image

```
Create a modern, minimalist logo for a coffee shop called 'The Daily Grind'. Clean, bold,
sans-serif font. Black and white. Put the logo in a circle. Use a coffee bean in a clever way.
```

Put the exact text in quotes. For long text, settle the wording first, then ask for the image.

## 6. Split into layers

Ask for a layer decomposition (3 to 6 layers) when you want to move or recolour parts later. Each layer is billed as a separate image.

## Price reminder

Standard tier per image: 1K $0.0336, 2K $0.0504, 4K $0.113, 8K $0.3402. Batch is half price with a 24-hour target. There is no free API tier. A side-by-side with the previous model is here: [Nano Banana 3 vs Nano Banana 2](https://nanobanana3.me/nano-banana-3-vs-nano-banana-2/).

## License

Text in this repository: CC BY 4.0. Prompt templates credited to Google's Gemini image generation documentation.
