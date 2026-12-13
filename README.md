# Sitar Eswar

I build research software, math tools for students, and interactive worlds. I started the Design Tech Math Tournament. Across these projects, I like making things that people can actually try, inspect, and help improve.

## Open-source research tools

### [Patient Voices](https://github.com/123123123123Sitar/patient-voices) · MIT

A toolkit for studying what patients describe in online communities. It runs language models locally, checks that the evidence they cite appears in the source text, and includes a blinded review app so people can assess results without seeing the model's judgment. Collaborators have reused the infrastructure in companion research. The public repo includes the pipelines, setup instructions, and aggregate examples; raw discussions aren't part of the release. Start with the README for the data boundaries and how to configure a run.

### [RetinaProgress](https://github.com/123123123123Sitar/glaucoma-future-diffusion) · MIT

A research prototype for using past retinal photographs to forecast changes over time. The source includes dataset adapters, tests that prevent the same patient's data from leaking across evaluation splits, and checks that withhold a prediction when required inputs or a validated checkpoint are missing. It's for research, not diagnosis or patient care.

### [Reddit to Spreadsheet](https://github.com/123123123123Sitar/reddit-to-spreadsheet) · MIT

A local app for turning subreddit posts and comments into an Excel workbook and compressed data files. It supports date ranges, filtering, and resumable exports for larger collections. The synthetic offline demo is the easiest way to try the workflow without collecting any real posts.

## Foster City Walk

**[Play in your browser](https://foster-city-walk.vercel.app/) · [Suggest a detail or report a bug](https://github.com/123123123123Sitar/123123123123Sitar/issues/new?template=foster-city-feedback.yml)**

I'm recreating Foster City in Godot at real-world scale, starting around Farragut Park. The test is whether someone who knows the neighborhood can recognize it by the bend in a road, how close the houses sit together, or the view across the lagoon. The demo lets you walk the streets, fly for an overhead view, and enter furnished fictional interiors. It's a work in progress, not a complete survey of the city.

I want this to grow into an open-source community project. The browser demo is public, and anyone can send feedback now; the editable game source isn't public yet. There's no in-game editor for the shared map. Here are ways to help today:

- **Know the area?** Point out a missing path, a driveway that meets the street at the wrong angle, a misplaced tree, or a landmark that feels off. Name a public landmark or mark the spot in a game screenshot.
- **Want to personalize a home in the game?** Sketch an original porch detail, planter, piece of furniture, or fictional room. If you model in Blender, share a preview of your own work and say where you imagine it fitting. Please don't upload private interior photos, actual floor plans, or copied listing imagery.
- **Want to playtest?** Walk under the bridge, try a doorway in flight mode, or follow a sidewalk around a bend. If you hit an invisible wall or see an obvious gap, include what you were doing and the browser or device you used.

A good first report can be one sentence: “On the path by the kayak racks, the handrail stops before the ramp does.” You don't need to write code or make a model to contribute.

## Math and education

- **[Design Tech Math Club](https://dtechmathclubwebsite.vercel.app/)** · [Website source](https://github.com/123123123123Sitar/dtechmathclubwebsite)  
  I started the Design Tech Math Tournament to give students a place to work on interesting problems together. The club site is built around student activities and competitions.
- **[Erdős Problem #730](https://github.com/123123123123Sitar/erdos-730)**  
  A computational notebook in repository form: exact-rational checks, reproducible searches, and certificates for experiments with the prime divisors of central binomial coefficients.

For other project feedback, open an issue on the relevant repository. Please leave personal information, raw research data, and credentials out of public reports.
