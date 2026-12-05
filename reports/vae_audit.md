# VAE Audit Report

## Batch summary

- Total images: 200
- Threshold: 230.8228
- Mean reconstruction score: 153.4959
- Images above threshold: 12
- Images flagged by the agent: 12

## Flagged images

| Image ID | Reconstruction score | Evidence |
|---|---:|---|
| img_018 | 254.9805 | Above threshold |
| img_027 | 250.9368 | Above threshold |
| img_069 | 232.5891 | Above threshold |
| img_070 | 252.9781 | Above threshold |
| img_073 | 239.8163 | Above threshold |
| img_092 | 234.2298 | Above threshold |
| img_100 | 245.8846 | Above threshold |
| img_111 | 235.8853 | Above threshold |
| img_122 | 340.5583 | Above threshold |
| img_141 | 239.5403 | Above threshold |
| img_143 | 236.9953 | Above threshold |
| img_169 | 244.0181 | Above threshold |

## Contact sheets

![Contact sheet](../figures/flagged_images_contact_sheet.png)

## Limitations

High reconstruction error does not necessarily mean that an image is an unseen digit. These flags are candidates for further review, not confirmed anomalies.
