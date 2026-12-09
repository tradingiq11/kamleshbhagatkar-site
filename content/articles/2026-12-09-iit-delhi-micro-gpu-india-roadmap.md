---
title: India's Indigenous GPU: The Minister Sees a Roadmap, and IIT Delhi Students Have Built a Micro-GPU
seo_title: India's Indigenous GPU: IIT Delhi Micro-GPU and the Roadmap
date: 2026-12-09
category: Current Affairs
summary: India's indigenous GPU: Vaishnaw says the path is visible. IIT Delhi students have a working micro-GPU design that now needs silicon and a first buyer.
place: New Delhi
---
On Monday, 7 December, Union Electronics and IT Minister Ashwini Vaishnaw spoke at Agenda AajTak 2026 about India's indigenous GPU effort. "In the chip, our path to AI GPU is visible," he said, as reported by The Open Press. "I still have a lot to do, but I can see a roadmap." He was careful about how long the semiconductor effort will take: "This is not a one or two-year journey. This is a 20-25 year journey." Business Today's account of the session says he acknowledged that more work is needed on indigenous AI GPUs. A month earlier, on 6 November, Open magazine had reported him saying that the roadmap for an indigenous graphics processing unit (GPU) chip was being finalised.

While that roadmap is being drawn, a small piece of GPU design already runs in a university lab in Delhi. On 24 September, ANI reported that researchers at the Electrical Engineering Department of IIT Delhi had built what they describe as the "first working, demonstrable indigenously designed micro-GPU from a university in India".

A recent InfoPack from [Beyond the FYP](https://beyondthefyp.com/infopack/indias-first-micro-gpu-will-the-small-chip-answer-the-big-questions) on India's first micro-GPU prompted this piece. It sent me back to the reports of that September announcement with one question: what would it take for a student design like this to become a product? I think the answer says a lot about whether the minister's roadmap will work.

## What IIT Delhi built

The project was led by two M.Tech students, Nammi Akash and M Ravi Teja, under the guidance of professors Jayadeva and Kaushik Saha. According to ANI, they wrote a custom floating-point GPU engine entirely in Register Transfer Language (RTL), the form in which chip hardware is described, and mapped it to a Spartan-7 FPGA. An FPGA is a programmable chip that engineers use for development and testing, as Electronics For You explains. On that board the team demonstrated programmable graphics rendering. The magazine also notes that the "first" claim is the team's own, made to its knowledge.

A micro-GPU of this kind draws pictures on small screens. The team lists the uses it has in mind: industrial control displays, low-cost human-machine interfaces, dashboard navigators for e-rickshaws, inland-water navigation terminals for small fishing boats, and educational e-book readers. It is a different class of chip from the AI GPU that Vaishnaw was speaking about.

It is also still a design running on a programmable board, and no chip has been fabricated. The team's stated next steps are an 8 to 16 core vector-style graphics processor, an optimised compiler and graphics software toolchain, and then a proof of concept on a 65 nm ASIC process. ANI reported that the team plans to seek funding for ASIC development, system integration and eventual commercialisation. None of the reports I read gives its speed or power consumption, so it cannot yet be compared with chips already on the market.

## Where it fits in Semicon 2.0

The government's own plan now puts design first. The Union Cabinet approved Semicon 2.0 on 15 July 2026 with an allocation of ₹1,27,500 crore, against ₹76,000 crore for the first phase. At SEMICON India 2026 in New Delhi on 17 September, Vaishnaw said the government will target at least 200 startups and companies designing chips in India, and Business Today reported that chip design is the first of the programme's six pillars.

The same report gives the base we are building on. Under the first phase more than 105 startups attempted chip design, and around 20 of them raised venture capital worth about ₹800 crore. Against a target of training 85,000 design engineers over ten years, 70,000 have been trained in four. The Semi-Conductor Laboratory at Mohali is being used to tape out student-designed chips. I wrote about that laboratory two days ago, in a piece on [the Mohali fire of 1989 and India's semiconductor comeback](https://kamleshbhagatkar.com/articles/2026-12-07-scl-mohali-fire-india-chip-comeback.html).

Kaushik Saha said the project helps students combine arithmetic hardware, programmable architectures, compilers and embedded systems, according to Swarajya. The training programme exists to produce engineers with that mix of skills, and the IIT Delhi design is the kind of result it was set up for: hardware designed in India, by Indian students, and owned here.

## What it means for Bharat

I read the micro-GPU as a small test of a large promise. If Semicon 2.0 cannot carry a working university design to silicon and then to a customer, it will struggle to do the same for an AI GPU that is many times harder.

The first gap is money for the 65 nm proof of concept. The team has said it plans to seek funding. A programme of ₹1,27,500 crore that names design as its first pillar should, in my view, have a clear and quick route for exactly this kind of request.

The second gap is a buyer. The uses the team names are modest ones for the Indian market, where price matters more than peak performance, and I think they are the right place to start.

There is a security argument as well. I wrote last month about how [China curbed exports of tunnel boring machines](https://kamleshbhagatkar.com/articles/2026-11-16-china-tunnel-boring-machine-curbs-india.html) that our infrastructure projects needed. Chips can be squeezed in the same way, and every design we own reduces that exposure a little, including the humble ones that sit inside a dashboard or a control panel.

## What to watch

Watch whether the IIT Delhi team finds funding for its 65 nm proof of concept, and where that chip is fabricated. Watch for the indigenous GPU roadmap that the minister said on 6 November was being finalised, and whether it has a place for university designs. And watch the count of chip design startups, which stood at more than 105 attempts under the first phase and has to reach 200 under the second.

## Sources

- [Beyond the FYP: India's First Micro-GPU: Will the Small Chip Answer the Big Questions?](https://beyondthefyp.com/infopack/indias-first-micro-gpu-will-the-small-chip-answer-the-big-questions)
- [The Open Press: India AI GPU: Vaishnaw Says Roadmap to Homegrown AI Chips Is Now Visible](https://theopenpress.in/article/vaishnaw-india-ai-gpu-roadmap-visible-semicon)
- [Business Today: 'I Told 45 Global CEOs: Teach Us' - Ashwini Vaishnaw Reveals How India Cracked Semiconductors](https://www.businesstoday.in/bt-tv/whats-hot/video/i-told-45-global-ceos-teach-us-ashwini-vaishnaw-reveals-how-india-cracked-semiconductors-571692-2026-12-08)
- [Open: India Aims to Become Global AI Application Capital, Says Ashwini Vaishnaw](https://openthemagazine.com/india/india-aims-to-become-global-ai-application-capital-says-ashwini-vaishnaw)
- [Devdiscourse (ANI): IIT Delhi researchers develop first indigenously designed micro-Graphics Processing Unit](https://www.devdiscourse.com/article/headlines/3981995-iit-delhi-researchers-develop-first-indigenously-designed-micro-graphics-processing-unit)
- [Asianet Newsable (ANI): IIT Delhi researchers design India's first indigenous micro-GPU chip](https://newsable.asianetnews.com/india/iit-delhi-researchers-design-india-s-first-indigenous-micro-gpu-chip-articleshow-ueo3pun)
- [Electronics For You: India's First Micro-GPU Targets Low-Cost Devices](https://www.electronicsforu.com/news/indias-first-micro-gpu-targets-low-cost-devices)
- [Swarajya: IIT Delhi Builds India's First Working Indigenous Micro-GPU, Aims To Cut Import Dependence](https://swarajyamag.com/news-brief/iit-delhi-builds-indias-first-working-indigenous-micro-gpu-aims-to-cut-import-dependence)
- [Business Today: Semicon 2.0: India targets 200 chip design startups and 1 lakh semiconductor technicians](https://www.businesstoday.in/technology/news/story/semicon-2-0-india-targets-200-chip-design-startups-and-1-lakh-semiconductor-technicians-556379-2026-09-18)
