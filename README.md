# Sitar Eswar

I build research software, math tools for students, and interactive worlds. I started the Design Tech Math Tournament. I like making things people can try for themselves, whether that's rerunning a research check, solving last year's contest problems, or walking around a neighborhood in their browser.

[Research tools](#research-tools) · [Foster City Walk](#foster-city-walk) · [Math and education](#math-and-education)

## Research tools

### Extracting Clinician-Reviewable Patient Experience Themes from Nine Online Health Communities with Locally Hosted Language Models

**[Manuscript](https://github.com/123123123123Sitar/patient-voices/blob/main/submission/amia-oral.pdf) · [Source and setup](https://github.com/123123123123Sitar/patient-voices) · [Report an issue](https://github.com/123123123123Sitar/patient-voices/issues) · MIT**

This project helps researchers find recurring experiences in public patient discussions without treating a language model's answers as evidence on their own. The research repository documents work across nine conditions, covering 7.3 million posts and comments. The code and aggregate examples are public; the raw discussions are not part of the release.

- **From discussion to finding.** The pipeline can sample discussions over time, group recurring themes by similarity, or look for observations that merit a closer read. The main analysis runs locally through Ollama.
- **A check a person can repeat.** Code checks whether each quoted passage appears verbatim in its source before it can support a finding. A separate review app lets people evaluate results without seeing the model's judgment. Collaborators have reused the infrastructure in companion research.
- **Start with the outputs.** Look through the aggregate examples and pipeline diagram before setting up local models. Reports about setup errors, misleading summaries, or small synthetic test cases are useful. Please don't attach original patient posts or identifying information to public issues.

### GIFT: Glaucoma Imaging of Future Trajectories

**[Manuscript](https://github.com/123123123123Sitar/glaucoma-future-diffusion/blob/main/docs/amia_hssp_extended_abstract.pdf) · [Source and quick checks](https://github.com/123123123123Sitar/glaucoma-future-diffusion) · [Evaluation protocol](https://github.com/123123123123Sitar/glaucoma-future-diffusion/blob/main/docs/progression_3y_protocol.md) · MIT**

GIFT asks how much a series of retinal photographs can tell us about what changes next. It handles images taken at irregular intervals and lets a researcher request a forecast at a particular horizon. The repository also documents a separate roughly three-year visual-field progression experiment. This is a research prototype, not a diagnostic or clinical tool.

- **Keep the experiment honest.** The data adapters normalize image metadata, then split by patient so that visits from the same person don't cross from training into evaluation. Tests cover missing fields, sequence timing, and label leakage.
- **A forecast and a generated scenario are different.** Forecasts use only information available at the earlier visits. A separate synthesis mode explores hypothetical conditions; its output isn't a prediction. The risk pipeline can withhold a score when it lacks the appropriate checkpoint.
- **Try the public checks first.** Run the unit tests or read the documented evaluation protocol before obtaining imaging data. Useful contributions include tests for unusual visit spacing, clearer setup errors, or reproducibility issues described without sharing patient images.

### Reddit to Spreadsheet

**[Source and offline demo](https://github.com/123123123123Sitar/reddit-to-spreadsheet#offline-demo-mode-rts_fake1) · [Report an issue](https://github.com/123123123123Sitar/reddit-to-spreadsheet/issues) · MIT**

This is a Python and Flask app for turning a defined slice of Reddit discussion into files you can work with. Pick a few communities, set the date range and an optional topic filter, and export a workbook with separate posts, comments, and summary sheets. The same download includes compressed structured records for further analysis.

- **Small and large exports work differently.** A normal run produces Excel and data files. A larger pull can run in resumable chunks and export compressed data without trying to squeeze everything into Excel.
- **Partial results are labeled.** The collector can switch archive sources when a request fails. If a hosted run reaches a time limit, it identifies the result as partial rather than implying it collected everything.
- **Try it without collecting real posts.** Start the app in its synthetic offline mode (`RTS_FAKE=1`) to test the whole export. A bug report using that demo is more useful than an archive of real posts. If you work with sensitive topics, aggregate findings and avoid redistributing identifying details.

## Foster City Walk

**[Play in your browser](https://foster-city-walk.vercel.app/) · [Suggest a detail or report a bug](https://github.com/123123123123Sitar/123123123123Sitar/issues/new?template=foster-city-feedback.yml)**

I'm recreating Foster City in Godot at real-world scale, starting around Farragut Park. The test is whether someone who knows the neighborhood can recognize it by the bend in a road, how close the houses sit together, or the view across the lagoon. The demo lets you walk the streets, fly for an overhead view, and enter furnished fictional interiors. It's a work in progress, not a complete survey of the city.

I want this to grow into an open-source community project. The browser demo is public, and anyone can send feedback now; the editable game source isn't public yet. There's no in-game editor for the shared map. Here are ways to help today:

- **Know the area?** Point out a missing path, a driveway that meets the street at the wrong angle, a misplaced tree, or a landmark that feels off. Name a public landmark or mark the spot in a game screenshot.
- **Want to personalize a home in the game?** Sketch an original porch detail, planter, piece of furniture, or fictional room. If you model in Blender, share a preview of your own work and say where you imagine it fitting. Please don't upload private interior photos, actual floor plans, or copied listing imagery.
- **Want to playtest?** Walk under the bridge, try a doorway in flight mode, or follow a sidewalk around a bend. If you hit an invisible wall or see an obvious gap, include what you were doing and the browser or device you used.

A good first report can be one sentence: “On the path by the kayak racks, the handrail stops before the ramp does.” You don't need to write code or make a model to contribute.

## Math and education

### Design Tech Math Club and DTMT

**[Club website](https://www.dtechmathclub.org/) · [Tournament archive](https://www.dtechmathclub.org/dtmt/archive) · [Website source](https://github.com/123123123123Sitar/dtechmathclubwebsite)**

I started the Design Tech Math Tournament to give students a place to tackle interesting math together. The club also runs Puzzle Night. The website is meant to be useful before and after an event: find what the club is running, then come back for past problems and other materials instead of losing them in a pile of links.

- **The tournament and the website are different kinds of work.** A tournament needs problems, testing, and a schedule people can understand. The site gives that work a public home. In the source, React handles the pages and navigation, Vite handles the build, and Firebase is part of the app's data stack.
- **Try a past round.** The archive is a better starting point than the source if you're here for the math. Start with a round you're curious about, then compare your approach with the published materials where available.
- **Help improve it.** A broken archive link, a schedule that's hard to read on a phone, or an unclear explanation is worth reporting. For contest problems, suggest a problem or alternate solution through the club's contact channels; please don't put student or registration information in a public issue.

### Almost Twins: Giant Numbers That Share Their Primes

*An informal paper, with proofs, on Erdős problem #730*

**[Paper](https://github.com/123123123123Sitar/erdos-730/blob/main/reports/paper.tex) · [Research workspace](https://github.com/123123123123Sitar/erdos-730) · [Original problem](https://www.erdosproblems.com/730) · [Verification script](https://github.com/123123123123Sitar/erdos-730/blob/main/src/verify_examples.py)**

Can two different central binomial coefficients have exactly the same prime divisors, and does it happen infinitely often? The repository explores this by looking closely at consecutive pairs. The distinction is important: matching prime sets doesn't mean the numbers are equal or even that those primes occur with the same exponents.

- **Check the same claim two ways.** The code computes prime supports with independent methods, including one based on carries in base *p*. A local criterion narrows down which primes can enter or leave the set between consecutive indices.
- **Keep proofs, searches, and guesses separate.** The workspace includes proof notes, exact arithmetic, named examples, and heuristic density models. The finite searches don't settle the infinitude question.
- **Reproduce something small first.** Run `python3 tests/test_all.py` and then `python3 src/verify_examples.py` from the repo root. A counterexample, a shorter proof of a stated lemma, or an independently reproduced search is a useful next contribution.

