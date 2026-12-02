# Image assets and licensing

All photography is licensed stock from [Pexels](https://www.pexels.com/license/). It is used as **stand-in photography** for a fictional business. No image depicts VoltEdge Electrical, its staff, clients or projects. Pexels and the photographers do not endorse this concept.

| File | Pexels ID | Photographer | Use | Source |
|---|---|---|---|---|
| `public/images/hero-electrician.jpg` | 27928760 | ranjeet . | Hero | https://www.pexels.com/photo/27928760/ |
| `public/images/service-rewiring.jpg` | 8469947 | Thirdman | Services index | https://www.pexels.com/photo/8469947/ |
| `public/images/service-consumer-unit.jpg` | 5767595 | Ksenia Chernaya | Services index | https://www.pexels.com/photo/5767595/ |
| `public/images/service-lighting.jpg` | 6021560 | Ksenia Chernaya | Services index | https://www.pexels.com/photo/6021560/ |
| `public/images/service-ev.jpg` | 5391510 | Ed Harvey | Services index | https://www.pexels.com/photo/5391510/ |
| `public/images/service-commercial.jpg` | 36631700 | DOAN THANH BINH | Services index | https://www.pexels.com/photo/36631700/ |
| `public/images/service-testing.jpg` | 34054464 | Bulat843 | Services index | https://www.pexels.com/photo/34054464/ |
| `public/images/why-electrician.jpg` | 21812146 | Shameer Vayalakkad Hydrose | Why VoltEdge | https://www.pexels.com/photo/21812146/ |
| `public/images/project-rewire.jpg` | 257736 | Pixabay | Concept project | https://www.pexels.com/photo/257736/ |
| `public/images/project-lighting.jpg` | 4800175 | Curtis Adams | Concept project | https://www.pexels.com/photo/4800175/ |
| `public/images/project-exterior.jpg` | 31737861 | Sharath G. | Concept project | https://www.pexels.com/photo/31737861/ |
| `public/images/project-ev.jpg` | 37576187 | Giant Asparagus | Concept project | https://www.pexels.com/photo/37576187/ |
| `public/images/project-commercial.jpg` | 33706880 | Shameer Vayalakkad Hydrose | Concept project | https://www.pexels.com/photo/33706880/ |
| `public/images/project-consumer-unit.jpg` | 5667685 | Nelson Axigoth | Concept project | https://www.pexels.com/photo/5667685/ |

## Before launch

1. Commission or license photography of the real team, vans, boards and completed projects.
2. Replace each file in `public/images/` and update the alt text in `src/data/site.ts` so it describes the real photograph.
3. Update `/credits` and remove `imageCredits` entries that no longer apply.
4. Get written permission from any client whose property appears.
5. Re-check that no image implies a credential, guarantee or result the business cannot support.

## Technical notes

- Downloaded from Pexels' image CDN at a maximum width of 1600px (2400px for the hero) and stored locally to avoid third-party runtime dependencies.
- Rendered through `next/image` with explicit `sizes`, fixed aspect-ratio containers and `object-cover`.
- A warm, slightly desaturated treatment is applied in CSS for visual consistency. No image is edited to misrepresent a project.
