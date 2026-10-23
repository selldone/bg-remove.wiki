# Selldone Background Removal

<p align="center">
  <img src="https://raw.githubusercontent.com/selldone/bg-remove/main/_docs/images/banner-bg-remove.jpg" alt="Selldone Background Removal — open-source AI background removal API" width="100%">
</p>

Selldone Background Removal is a self-hosted [FastAPI](https://fastapi.tiangolo.com/) service that removes the background from images using deep learning. Send an image to `POST /remove-bg` and receive a transparent PNG at the original size. It uses the pre-trained **IS-Net** model from [DIS](https://xuebinqin.github.io/dis/index.html) (recommended) or the earlier **U²-Net** model, and runs on CPU or an NVIDIA GPU.

## Start here

- First time? Follow [Getting Started](Getting-Started) to install, download the model and make your first call.
- Integrating it into an app? See the [API Reference](API-Reference) and [Client Examples](Client-Examples).
- Choosing a model? Read [Models](Models).
- Running it on a server? Read [Deployment](Deployment).

## Page map

| Page | What you'll learn |
|---|---|
| [Getting Started](Getting-Started) | Prerequisites, install, model download, first request. |
| [API Reference](API-Reference) | The `/remove-bg` endpoint: request, response, headers, errors. |
| [Models](Models) | IS-Net vs U²-Net, weight files, inference settings, how the mask is applied. |
| [Client Examples](Client-Examples) | cURL, Python, JavaScript and PHP examples. |
| [Deployment](Deployment) | Host binding, GPU, workers, reverse proxy and security. |
| [FAQ](FAQ) | Common questions and troubleshooting. |

## At a glance

| Item | Value |
|---|---|
| Language / framework | Python, FastAPI, PyTorch |
| Endpoint | `POST /remove-bg` (multipart field `file`) |
| Output | `image/png` with transparent background |
| Models | IS-Net `isnet-general-use.pth` (new), U²-Net `u2net.pth` (old) |
| Run | `uvicorn service.app:app --host localhost --port 8000` |
| License | GPL-3.0 |

<p align="center">
  <img src="https://raw.githubusercontent.com/selldone/bg-remove/main/_docs/images/sample-ai-bg-remove.jpg" alt="Sample results of AI background removal" width="100%">
</p>

## Where it fits

Background removal is an independent microservice with no dependency on other Selldone packages. In a Selldone workflow it prepares clean product images before they are uploaded with the [Backoffice SDK](https://github.com/selldone/backoffice-sdk) and displayed in a [Storefront](https://github.com/selldone/storefront).

<p align="center">
  <a href="https://github.com/selldone#ecosystem"><img src="https://raw.githubusercontent.com/selldone/.github/main/profile/assets/selldone-ecosystem.jpg" alt="Selldone open-source ecosystem" width="100%"></a>
</p>

## Related projects

- [backoffice-sdk](https://github.com/selldone/backoffice-sdk) — Admin API client; upload images to products ([wiki](https://github.com/selldone/backoffice-sdk/wiki)).
- [storefront](https://github.com/selldone/storefront) — Production-ready Vue 3 storefront ([wiki](https://github.com/selldone/storefront/wiki)).
- [excel](https://github.com/selldone/excel) — Excel templates for bulk product import.
- [gpt](https://github.com/selldone/gpt) — Custom GPT for Selldone ([wiki](https://github.com/selldone/gpt/wiki)).
- [All Selldone repositories](https://github.com/selldone)

## Credit

IS-Net comes from **Highly Accurate Dichotomous Image Segmentation (DIS)** — https://xuebinqin.github.io/dis/index.html. U²-Net — https://github.com/xuebinqin/U-2-Net.

## Next steps

- [Getting Started](Getting-Started)
- [API Reference](API-Reference)
- [Repository README](https://github.com/selldone/bg-remove#readme)
