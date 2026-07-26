---
theme: ./theme
themeConfig:
  primary: '#1ab3cc'
  darkMode: false
background: /header.webp
title: "From Graph Spectra to Brain Growth Charts"
info: |
  ## AP-CCN 2026 Oral
  From Graph Spectra to Brain Growth Charts: Multiscale Normative Mapping of the Human Cerebral Cortex
class: text-center
drawings:
  persist: false
transition: slide-left
transitionDuration: 2000
mdc: true
katex: true
favicon: "/favicon.ico"
export:
  withClicks: true
  scale: 2
  wait: 2000
---

<h1 class="text-3xl font-700 mt-3" style="font-size: 2.5rem; line-height: 1.1;">From Graph Spectra to Brain Growth Charts</h1>

<div class="text-2xl text-teal-100 font-700 mt-3">Multiscale Normative Mapping of the Human Cerebral Cortex</div>

<div class="text-lg text-teal-300 mt-4"> 2026 &middot; Asia-Pacific Computational and Cognitive Neuroscience Conference </div>

<div class="abs-tl m-6 text-xl">
  <a href="https://sina-mansour.github.io/" target="_blank" class="slidev-icon-btn">
    <carbon:user-avatar-filled />
  </a>
  <a href="https://github.com/sina-mansour" target="_blank" class="slidev-icon-btn">
    <carbon:logo-github />
  </a>
</div>

<!-- Previous logo-image title mark (restore for a future version that has a real logo):
<div class="abs-br m-6">
  <img src="./assets/white_logo.png" alt="OHBM 2026 logo" class="h-36 w-auto" style="filter: drop-shadow(0 2px 8px rgba(0,0,0,0.5));">
</div>
-->
<div class="abs-br mb-10 mr-6">
  <div class="font-700 text-white" style="font-size: 2.8rem; line-height: 1; letter-spacing: 0.01em; text-shadow: 0 2px 8px rgba(0,0,0,0.5);">AP-CCN<span class="text-teal-200">26</span></div>
</div>

<div class="abs-bl m-6 flex items-center gap-2">
  <img src="./assets/Avatar_v1.webp" alt="Avatar photo" width="80">
  <div>
    <div class="text-4 text-left">Sina Mansour L.</div>
    <div class="text-2 text-left italic">National University of Singapore</div>
    <div class="text-2 text-left italic">University of Melbourne</div>
  </div>
</div>

<div class="abs-tr m-6 text-sm text-right">
  <carbon:calendar /> 27 July 2026 <br/>
  <carbon:location /> National University of Singapore
</div>

<!--
Title slide. Keep it to a few seconds: name the work, the session, then move into the motivating question.
-->


---
layout: default
transition: slow-fade
---

# Overview

🗺️ Talk outline

<ul class="text-5 mt-8" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <BulletItem v-click="1" :hide-arrow-at="2">Background and Motivation</BulletItem>
  <BulletItem v-click="2" :hide-arrow-at="3">The Spectral Normative Model (Method)</BulletItem>
  <BulletItem v-click="3" :hide-arrow-at="4">Cortical Thickness Growth Gradients</BulletItem>
  <BulletItem v-click="4" :hide-arrow-at="5">Practical Insights in Alzheimer's Disease</BulletItem>
  <BulletItem v-click="5">Concluding Remarks</BulletItem>
</ul>

<myFooter />

<!--
Roadmap for the talk. Walk the five parts briefly so the audience knows where we are headed, then move into the motivation.
-->


---
layout: default
transition: slow-fade
---

# Normative Modelling

ℹ️ Background

<ul class="text-5" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <BulletItem v-click="1" :hide-arrow-at="2">
    Characterises the <b>population-level distribution</b> of a phenotype to detect <b>individual deviations</b>.
  </BulletItem>
</ul>

<SlideImage v-click="2" src="./assets/normative_chart.webp" :cx="32" :cy="60" :w="30" :h="38.1" />
<SlideImage v-click="2" src="./assets/normative_landscape.webp" :cx="68" :cy="60" :w="30" :h="34.3" />

<SlideText :appear-at="2" :cx="71" :cy="80.5" :w="26">
  <div class="text-right text-3 text-teal-600"><a href="https://doi.org/10.1038/s41380-019-0441-1" target="_blank">Marquand et al. (2019)</a></div>
</SlideText>

<myFooter />

<!--
A brief primer for anyone not steeped in this literature. A normative model learns the expected distribution of a phenotype in a reference population, conditioned on covariates such as age and sex. Rather than comparing group means, it places each individual within that distribution, so a single scan yields a centile or a z score. The picture on the right is the same idea drawn as a landscape: the normative range is a region, and an individual either sits inside it or falls outside.
-->


---
layout: default
transition: slow-fade
---

# Normative Modelling

🎯 The promise

<ul class="text-5" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <BulletItem v-click="1" :hide-arrow-at="2">
    To move beyond case-control contrasts and group average reports to capture the <b>heterogeneity</b> of individual deviations.
  </BulletItem>
</ul>

<SlideImage v-click="2" src="./assets/deviation_patterns.webp" :cx="50" :cy="58.5" :w="88" :h="24.9" />

<SlideText :appear-at="2" :cx="81" :cy="72" :w="26">
  <div class="text-right text-3 text-teal-600"><a href="https://doi.org/10.1016/j.biopsych.2015.12.023" target="_blank">Marquand et al. (2016)</a></div>
</SlideText>

<myFooter />

<!--
This is what makes the framework attractive. A case-control design assumes panel A: one clean group difference. In reality clinical populations look more like B, C and D, where patients deviate in different directions, to different degrees, and overlap heavily with controls. Normative modelling gives each person their own deviation map, so heterogeneity becomes the signal rather than the noise.
-->


---
layout: default
transition: slow-fade
---

# Brain Charting

📈 Background

<ul class="text-5" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <BulletItem v-click="1" :hide-arrow-at="2">
    Applied to the brain, this yields <b>lifespan growth charts</b> for imaging phenotypes.
  </BulletItem>
  <BulletItem v-click="2" :hide-arrow-at="3">
    The brain's analogue of paediatric <b>height and weight</b> charts, built at population scale.
  </BulletItem>
</ul>

<SlideImage v-click="3" src="./assets/brainchart.webp" :cx="50" :cy="61" :w="54" :h="44.7" />

<SlideText :appear-at="3" :cx="64" :cy="84" :w="26">
  <div class="text-right text-3 text-teal-600"><a href="https://doi.org/10.1038/s41586-022-04554-y" target="_blank">Bethlehem et al. (2022)</a></div>
</SlideText>

<myFooter />

<!--
Applied to neuroimaging, normative models become brain charts. Bethlehem and colleagues aggregated over one hundred thousand scans to chart global brain phenotypes from mid-gestation to late adulthood, exactly as paediatricians chart height and weight. This is the reference point for everything that follows: the charts exist, they are useful, and the question is what resolution they can reach.
-->


---
layout: default
transition: slow-fade
---

# Conventional Normative Modelling

🎯 The direct model

<ul class="text-5" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <BulletItem v-click="1" :hide-arrow-at="2">
    Infers the normative range of <b>one predefined phenotype</b> (y) from a set of covariates (X).
  </BulletItem>
  <BulletItem v-click="5">
    <span class="text-orange-500 font-bold">Every new query needs a new model.</span>
  </BulletItem>
</ul>

<SlideImage v-click="[2,4]" src="./assets/equation.webp" :cx="50" :cy="50" :w="66" :h="12.7" />

<SlideText :appear-at="2" :disappear-at="4" :cx="72" :cy="58" :w="26">
  <div class="text-right text-3 text-teal-600"><a href="https://doi.org/10.1101/2021.06.14.448106" target="_blank">Dinga et al. (2021)</a></div>
</SlideText>

<SlideImage v-click="[3,4]" src="./assets/phenotype.webp" :cx="43" :cy="71" :w="12" :h="17.9" />

<SlideText :appear-at="3" :disappear-at="4" :cx="66" :cy="67" :w="28">
  <div class="text-left text-4 text-slate-700">y: a <b>single</b> region, parcel, or vertex</div>
</SlideText>

<SlideImage v-click="4" src="./assets/direct.webp" :cx="50" :cy="62" :w="90" :h="40.6" :x0="0" :x1="1" :y0="0.15" :y1="1" />

<myFooter />

<!--
So how are these charts actually built? Conventionally, by a direct normative model. You fix a phenotype y in advance, say the average thickness of one parcel, you collect covariates X such as age, sex and site, and you fit a distribution of y given X. The block diagram shows the full pipeline: a query region, an imaging biobank, a covariate table, model fitting, and finally the assessment of where an individual sits. It works well, and this is exactly how the population-scale brain charts were produced. The limitation is structural though. The phenotype has to be chosen before fitting, and each phenotype needs its own model. If you want a chart at every vertex, that is hundreds of thousands of independent models, each blind to the fact that neighbouring vertices are strongly related. That is computationally prohibitive and statistically wasteful, and it is what motivated us to look for a different representation.
-->


---
layout: default
transition: slow-fade
---

# Spectral Normative Modelling (SNM)

⚙️ The method in brief

<ul class="text-5" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <BulletItem v-click="2" :hide-arrow-at="5">
    Use <b>graph spectral decomposition</b> to compress and reconstruct normative ranges.
  </BulletItem>
</ul>

<!-- Click 1: the two piers fly in from off-slide and the bridge stretches out between them. -->

<SlideText :appear-at="1" :disappear-at="2" :cx="15" :cy="50" :w="22" :initial="{ x: -300 }">
  <div class="text-center text-7 text-primary font-700 leading-tight">Normative<br>Modelling</div>
</SlideText>

<SlideText :appear-at="1" :disappear-at="2" :cx="85" :cy="50" :w="22" :initial="{ x: 300 }">
  <div class="text-center text-7 text-primary font-700 leading-tight">Brain<br>Eigenmodes</div>
</SlideText>

<!-- Explicit `enter` only for the spring; `leave` rewinds to `initial` on its own. -->
<SlideImage v-click="[1,2]" src="./assets/bridge.webp" :cx="50" :cy="52" :w="48" :h="32.3" :y0="0.15" :y1="0.88"
  :initial="{ scaleX: 0 }"
  :enter="{ scaleX: 1, transition: { type: 'spring', stiffness: 120, damping: 7 } }" />

<!-- Clicks 3 to 5: the machinery behind the metaphor. -->

<SlideImage v-click="[3,5]" src="./assets/idea.webp" :cx="50" :cy="50" :w="83" :h="28.4" />

<SlideImage v-click="[4,5]" src="./assets/reconstruction.webp"
  :cx="50" :cy="79" :w="32" :h="15.9"
  :initial="{ scale: 0.1, opacity: 0 }" />

<SlideImage v-click="5" src="./assets/snm.webp" :cx="50" :cy="60" :w="62" :h="60" />

<!-- Walks the framework figure: eigenmode inputs, then the modes, then the fit.
     Coordinates are [x0, y0, x1, y1] as fractions of the SLIDE, not the figure. -->
<SlideHighlight v-click="[6, 14]"
  :click-6="{ x0: 0.20, y0: 0.355, x1: 0.34, y1: 0.55 }"
  :click-7="{ x0: 0.34, y0: 0.355, x1: 0.465, y1: 0.55 }"
  :click-8="{ x0: 0.465, y0: 0.355, x1: 0.58, y1: 0.55 }"
  :click-9="{ x0: 0.58, y0: 0.355, x1: 0.8, y1: 0.55 }"
  :click-10="{ x0: 0.23, y0: 0.6, x1: 0.322, y1: 0.793 }"
  :click-11="{ x0: 0.23, y0: 0.6, x1: 0.567, y1: 0.793 }"
  :click-12="{ x0: 0.2, y0: 0.585, x1: 0.578, y1: 0.895 }"
  :click-13="{ x0: 0.59, y0: 0.585, x1: 0.803, y1: 0.895 }"
/>

<!-- The payoff, once the walkthrough is done. Enters from the right to match its side. -->
<SlideText :appear-at="14" :cx="90" :cy="70" :w="17" :initial="{ x: 50, opacity: 0 }">
  <div class="text-5 text-orange-500 font-bold leading-tight">One model,<br><span class="italic">any</span> query</div>
  <div class="text-3 text-slate-500 leading-snug mt-2">vertex &middot; parcel<br>network &middot; whole cortex</div>
</SlideText>

<myFooter />

<!--
Our answer is Spectral Normative Modelling, and the idea is to bridge two literatures that have so far stayed separate: normative modelling on one side, and brain eigenmodes, the graph-spectral description of cortical geometry and connectivity, on the other. Here is what that means concretely. The basis we bridge to is the set of connectome eigenmodes: the eigenvectors of the structural connectome's graph Laplacian, ordered from low to high graph frequency. The low modes are smooth and global, the high modes are fine and local, so together they form a natural multiscale description of the cortex. Any cortical map can be written as a weighted sum of these modes plus a residual, so a truncated set of k modes gives a compact reconstruction of the map. That is the compression step. The full framework then has two blocks. First, eigenmode construction: diffusion MRI, tractography, the connectome, and its eigenmodes. Second, spectral model fitting: we project each subject's thickness map into the mode basis to get spectral coefficients, and fit the normative model on those coefficients rather than on any predefined region. Because the basis is shared and linear, we can recombine the fitted modes afterwards to reconstruct the normative range for any query we like, a vertex, a parcel, or a whole network, all from one fitted model. So the model becomes flexible in both space and resolution, and the phenotype no longer has to be chosen before fitting. That is the flexibility conventional direct models do not have.
-->


---
layout: default
transition: slow-fade
---

# Model Training

🧪 Healthy lifespan sample

<ul class="text-5" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <BulletItem v-click="1" :hide-arrow-at="2">
    Dataset: <b>78,405</b> QC'd healthy scans &middot; <b>30</b> datasets &middot; <b>189</b> site/scanner combinations &middot; ages <b>5 to 95</b>, split <b>80/20</b> into training and test sets.
  </BulletItem>
  <BulletItem v-click="2">
    Direct and spectral models were trained on the <b>same</b> sample: direct models on precomputed phenotypes per query, SNM, once, without knowledge of queries, on vertex-wise thickness encoded by eigenmodes.
  </BulletItem>
</ul>

<SlideImage v-click="[1,2]" src="./assets/sample.webp" :cx="50" :cy="62" :w="88" :h="47" />

<myFooter />

<!--
Both model families were trained on the same large, quality-controlled lifespan sample: 78,405 scans drawn from 30 datasets and 189 sites, spanning ages 5 to 95, split eighty twenty into training and test sets. Call out the 78,405 figure explicitly. The important detail for what comes next is that the comparison is like for like. The direct models were each trained on a predefined phenotype, one model per query, exactly as convention dictates. SNM was trained once on vertex-wise thickness maps encoded in the eigenmode basis. Same data, same split, so any difference in performance is down to the representation rather than the sample.
-->


---
layout: default
transition: slow-fade
---

# Model Validation

🎖️ Performance

<!-- Kept to a third of the width so it clears the figure, which starts at x 34%. -->
<div class="w-[25%]">
  <ul class="text-4" v-click="[1,6]" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
    <BulletItem v-click="1" :hide-arrow-at="2">
      Held-out accuracy benchmarked against direct models.
    </BulletItem>
    <BulletItem v-click="2" :hide-arrow-at="3">
      Three <b>query families</b> were used for validation.
    </BulletItem>
  </ul>
</div>

<!-- One figure, walked by cropping. Crop fractions are measured from the source
     image (6105x3732); containerStates keeps each container's aspect matched to
     its crop, otherwise object-fit: cover would trim it further.
       header       y 0.015-0.054     growth-chart column  x 0.009-0.296
       row 1        y 0.060-0.332     metric columns       x 0.307-0.993
       row 2        y 0.370-0.641     legend box           x 0.312-0.988,
       row 3        y 0.679-0.951                          y 0.955-0.992
     All three row crops are 0.290 tall, so they share one container. -->
<SlideImage v-click="1" src="./assets/performance.webp"
  :cx="61" :cy="53" :w="68" :h="74"
  :containerStates="{
    2: { cx: 61, cy: 53, w: 20, h: 74 },
    3: { cx: 61, cy: 53, w: 50, h: 53.8 },
    6: { cx: 61, cy: 53, w: 68, h: 74 },
  }"
  :cropStates="{
    2: { x0: 0, x1: 0.4, y0: 0., y1: 1 },
    3: { x0: 0, x1: 0.4, y0: 0.050, y1: 0.340 },
    4: { x0: 0, x1: 1, y0: 0.360, y1: 0.650 },
    5: { x0: 0, x1: 1, y0: 0.670, y1: 0.960 },
    6: { x0: 0, x1: 1, y0: 0, y1: 1 },
  }" />

<SlideText :appear-at="7" :disappear-at="8" :cx="16" :cy="60" :w="18" :h="30">
  <p class="text-4">Validated across a range of different <b>number of eigenmodes</b>.</p>
</SlideText>

<!-- Legend strip, mapped into slide space from the figure box (x 34.35 to 89.65,
     y 27 to 87) using the measured legend fractions above. -->
<SlideHighlight v-click="[7, 9]"
  :click-7="{ x0: 0.482, y0: 0.864, x1: 0.943, y1: 0.895 }" 
  :click-8="{ x0: 0.475, y0: 0.155, x1: 0.95, y1: 0.91 }" />

<myFooter />

<!--
Does the compression cost anything? This figure is the answer. The left column shows an exemplary growth chart for each of three query families, and the three columns of violins are mean absolute error, explained variance, and mean standardised log loss on held-out data, with green as the direct model and the reds and purples as SNM at increasing numbers of modes. Walk the three rows in turn: brain-wide queries, regional queries, then high-resolution queries. In every case the direct model is the benchmark to beat, since it was fitted for that specific query. The story is in the mode count. With only ten or a hundred modes the reconstruction is too coarse and SNM underperforms, especially for fine-grained queries. From roughly a thousand modes onward, SNM sits on top of the direct model across all three families. So one spectral model, queried afterwards at whatever resolution we like, matches a bespoke model fitted for each query individually. That is the result that licenses everything in the rest of the talk.
-->


---
layout: default
transition: slow-fade
---

# Vertex-resolution normative estimates

🗺️ SNM outputs

<ul class="text-5" v-click="[1,2]" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <BulletItem v-click="1" :hide-arrow-at="2">
    At any age, SNM estimates the <b>mean</b> thickness, <b>inter-individual variability</b>, and the <b>annual % rate of change</b> at every vertex.
  </BulletItem>
</ul>

<SlideImage v-click="[1,2]" src="./assets/vertex.webp" :cx="50" :cy="58" :w="83" :h="39" />

<SlideImage v-click="2" src="./assets/lifespan.webp" :cx="50" :cy="55" :w="82" :h="67" />

<myFooter />

<!--
Once SNM is trained, the model gives vertex-resolution normative estimates of three things at any age: the mean cortical thickness, the inter-individual variability around that mean, and crucially the annual percent rate of change. Here is how those estimates look across the lifespan. Already you can see hints of organisational structure: regional differences in mean thickness, where variability concentrates, and which regions change fastest at different ages. Let the figure breathe; don't talk about gradients yet.
-->


---
layout: default
transition: slow-fade
---

# Thickness Growth Gradients

🌟 From trajectories to gradients

<SlideText :appear-at="1" :disappear-at="2" :cx="38" :cy="34" :w="60" :h="24">
  <p class="text-5 text-left"><b>PCA</b> on vertex trajectories: <b>3 gradients</b> explain <b>over 90%</b> of variance, the <b>Thickness Growth Gradients</b> (TGG1 to TGG3)</p>
</SlideText>

<SlideImage v-click="[1,5]" src="./assets/tgg_components.webp" :cx="82" :cy="52" :w="19" :h="81" :x0="0" :x1="0.21" :y0="0" :y1="1" />

<SlideText :appear-at="2" :disappear-at="3" :cx="38" :cy="34" :w="60" :h="24">
  <p class="text-5 text-left">SNM answers <b>arbitrary post-hoc queries</b> on the trained model</p>
</SlideText>

<SlideText :appear-at="3" :disappear-at="4" :cx="38" :cy="34" :w="60" :h="24">
  <p class="text-5 text-left">Define spatial <b>strata</b> along each gradient's centiles</p>
</SlideText>

<SlideImage v-click="[3,4]" src="./assets/strata_characteristics_TGG1.webp" :cx="40" :cy="62" :w="44" :h="52" />

<SlideText :appear-at="[4,5]" :cx="38" :cy="34" :w="60" :h="24">
  <p class="text-5 text-left">Query <b>normative trajectories</b> within each stratum</p>
</SlideText>

<SlideImage v-click="[4,5]" src="./assets/strata_charts_TGG1.webp" :cx="40" :cy="62" :w="44" :h="52" />

<myFooter />

<!--
To make sense of these vertex-wise trajectories, we applied PCA. Three components together explain over 90% of the variance: the Thickness Growth Gradients, TGG1, TGG2 and TGG3. In the rest of the talk I'll characterise each and link it to existing cortical hierarchies. One thing worth flagging: SNM lets us probe arbitrary post-hoc normative questions on the pretrained model. To interpret a gradient, we define spatially delineated strata along it and query the normative trajectory within each stratum. That's the engine behind the trajectory plots coming up. Let the visual carry the load.
-->


---
layout: default
transition: slow-fade
---

# TGG1: stable global organisation

1️⃣ Age-invariant axis

<SlideImage v-click="1" src="./assets/tgg1_row.webp"
  :cx="17.5" :cy="53" :w="17.2" :h="26"
  :x0="0" :x1="0.209" :y0="0" :y1="1"
  :cropStates="{ 1: { x1: 0.209 }, 2: { x1: 0.395 }, 3: { x1: 0.597 }, 5: { x1: 0.80 }, 6: { x1: 1.0 } }"
  :containerStates="{ 1: { cx: 17.5, w: 17.2 }, 2: { cx: 25.15, w: 32.5 }, 3: { cx: 33.45, w: 49.1 }, 5: { cx: 41.8, w: 65.8 }, 6: { cx: 50.0, w: 82.2 } }" />

<SlideImage v-click="1" src="./assets/value_cbar.webp" :cx="18.5" :cy="67" :w="16" :h="6.05" />
<SlideImage v-click="2" src="./assets/centile_cbar.webp" :cx="33.72" :cy="67" :w="15" :h="5.94" />

<!-- sketched red box around the thickness plot (column 3) -->
<div v-mark="{ at: 4, color: '#e11', type: 'box', strokeWidth: 3 }" class="absolute" style="left: 45.8%; top: 44%; width: 11.7%; height: 19%;"></div>

<SlideText :appear-at="1" :disappear-at="2" :cx="50" :cy="29" :w="84">
  <p class="text-5 text-center">Values along <b>Thickness Growth Gradient 1</b></p>
</SlideText>
<SlideText :appear-at="2" :disappear-at="3" :cx="50" :cy="29" :w="84">
  <p class="text-5 text-center">Converting values to <b>centiles</b></p>
</SlideText>
<SlideText :appear-at="3" :disappear-at="5" :cx="50" :cy="29" :w="84">
  <p class="text-5 text-center"><b>Mean thickness</b> estimates for each stratum along the gradient</p>
</SlideText>
<SlideText :appear-at="5" :disappear-at="6" :cx="50" :cy="29" :w="84">
  <p class="text-5 text-center"><b>Percent change rate</b> along the gradient strata</p>
</SlideText>
<SlideText :appear-at="6" :cx="50" :cy="29" :w="84">
  <p class="text-5 text-center">Association with the <b>average cortical thickness map</b> <span class="text-3 text-teal-600">(<a href="https://doi.org/10.1038/nature18933" target="_blank">Glasser et al. 2016</a>)</span></p>
</SlideText>

<myFooter />

<!--
TGG1 captures the stable, age-invariant axis of cortical thickness organisation: paralimbic and association cortices at one end, primary sensorimotor at the other. It correlates with mean cortical thickness at r = 0.91, recapitulating the canonical sensorimotor-to-association hierarchy across the entire lifespan.
-->


---
layout: default
transition: slow-fade
---

# TGG2: aging-related thinning

2️⃣ Late-life decline

<SlideImage v-click="1" src="./assets/tgg2_row.webp"
  :cx="15.4" :cy="53" :w="18.3" :h="26"
  :x0="0" :x1="0.209" :y0="0" :y1="1"
  :cropStates="{ 1: { x1: 0.209 }, 2: { x1: 0.395 }, 3: { x1: 0.597 }, 4: { x1: 0.80 }, 6: { x1: 1.0 } }"
  :containerStates="{ 1: { cx: 15.4, w: 18.3 }, 2: { cx: 23.5, w: 34.6 }, 3: { cx: 32.4, w: 52.3 }, 4: { cx: 41.25, w: 70.0 }, 6: { cx: 50.0, w: 87.5 } }" />

<SlideImage v-click="1" src="./assets/value_cbar.webp" :cx="16.4" :cy="67" :w="16" :h="6.05" />
<SlideImage v-click="2" src="./assets/centile_cbar.webp" :cx="32.68" :cy="67" :w="15" :h="5.94" />

<!-- sketched red box around the change-rate plot (column 4) -->
<div v-mark="{ at: 5, color: '#e11', type: 'box', strokeWidth: 3 }" class="absolute" style="left: 67.4%; top: 42%; width: 8.5%; height: 21%;"></div>

<SlideText :appear-at="1" :disappear-at="2" :cx="50" :cy="29" :w="84">
  <p class="text-5 text-center">Values along <b>Thickness Growth Gradient 2</b></p>
</SlideText>
<SlideText :appear-at="2" :disappear-at="3" :cx="50" :cy="29" :w="84">
  <p class="text-5 text-center">Converting values to <b>centiles</b></p>
</SlideText>
<SlideText :appear-at="3" :disappear-at="4" :cx="50" :cy="29" :w="84">
  <p class="text-5 text-center"><b>Mean thickness</b> estimates for each stratum along the gradient</p>
</SlideText>
<SlideText :appear-at="4" :disappear-at="6" :cx="50" :cy="29" :w="84">
  <p class="text-5 text-center"><b>Percent change rate</b> along the gradient strata</p>
</SlideText>
<SlideText :appear-at="6" :cx="50" :cy="29" :w="84">
  <p class="text-5 text-center">Association with <b>aging-related thickness decline</b></p>
</SlideText>

<myFooter />

<!--
TGG2 isolates aging-related thinning, concentrated in premotor and superior temporal regions. It correlates strongly with our Aging Thickness Decline map (r = 0.88) and aligns with a transcriptional component enriched for metabolic processes.
-->


---
layout: default
transition: slow-fade
---

# TGG3: developmental pruning

3️⃣ Early-life thinning

<SlideImage v-click="1" src="./assets/tgg3_row.webp"
  :cx="16.98" :cy="53" :w="17.45" :h="26"
  :x0="0" :x1="0.209" :y0="0" :y1="1"
  :cropStates="{ 1: { x1: 0.209 }, 2: { x1: 0.395 }, 3: { x1: 0.597 }, 4: { x1: 0.80 }, 6: { x1: 1.0 } }"
  :containerStates="{ 1: { cx: 16.98, w: 17.45 }, 2: { cx: 24.74, w: 32.99 }, 3: { cx: 33.18, w: 49.86 }, 4: { cx: 41.65, w: 66.81 }, 6: { cx: 50.0, w: 83.51 } }" />

<SlideImage v-click="1" src="./assets/value_cbar.webp" :cx="17.98" :cy="67" :w="16" :h="6.05" />
<SlideImage v-click="2" src="./assets/centile_cbar.webp" :cx="33.48" :cy="67" :w="15" :h="5.94" />

<!-- sketched red box around the change-rate plot (column 4) -->
<div v-mark="{ at: 5, color: '#e11', type: 'box', strokeWidth: 3 }" class="absolute" style="left: 61.9%; top: 44.5%; width: 4.1%; height: 19%;"></div>

<SlideText :appear-at="1" :disappear-at="2" :cx="50" :cy="29" :w="84">
  <p class="text-5 text-center">Values along <b>Thickness Growth Gradient 3</b></p>
</SlideText>
<SlideText :appear-at="2" :disappear-at="3" :cx="50" :cy="29" :w="84">
  <p class="text-5 text-center">Converting values to <b>centiles</b></p>
</SlideText>
<SlideText :appear-at="3" :disappear-at="4" :cx="50" :cy="29" :w="84">
  <p class="text-5 text-center"><b>Mean thickness</b> estimates for each stratum along the gradient</p>
</SlideText>
<SlideText :appear-at="4" :disappear-at="6" :cx="50" :cy="29" :w="84">
  <p class="text-5 text-center"><b>Percent change rate</b> along the gradient strata</p>
</SlideText>
<SlideText :appear-at="6" :cx="50" :cy="29" :w="84">
  <p class="text-5 text-center">Association with <b>developmental cortical pruning</b></p>
</SlideText>

<myFooter />

<!--
TGG3 captures early-life developmental pruning: sharp thinning in primary and unimodal cortex during ages 5 to 20, correlating with our Developmental Cortical Pruning map at r = -0.76. It aligns with a gene expression component enriched for synaptic plasticity. Slides 4c-4e share the same visual template; the repetition makes the three-gradient story land.
-->


---
layout: default
transition: slow-fade
---

# Cytoarchitectonic alignment

🔬 From idiotypic to paralimbic

<ul class="text-5" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <BulletItem v-click="1" :hide-arrow-at="2">
    Each TGG aligns with the cortex's <b>laminar cytoarchitectonic hierarchy</b> <span class="text-3 text-teal-600">(<a href="https://doi.org/10.1093/brain/121.6.1013" target="_blank">Mesulam, 1998</a>)</span>
  </BulletItem>
</ul>

<SlideImage v-click="1" src="./assets/laminar_cytoarchitecture.webp" :cx="50" :cy="56" :w="84" :h="38" />

<SlideText :appear-at="1" :cx="50" :cy="86" :w="80" :h="12">
  <p class="text-4 text-center">All three omnibus tests survive FDR correction using spatial-autocorrelation-preserving nulls.</p>
</SlideText>

<myFooter />

<!--
Each gradient aligns with the cortex's established laminar cytoarchitectonic hierarchy, both Mesulam's laminar differentiation levels and Von Economo cell-type classes. This places the TGGs within a well-known organisational framework of cortical microstructure. All three omnibus tests survive FDR correction using BrainSMASH spatial-autocorrelation-preserving nulls, so the alignment is statistically robust. Lead with the alignment; mention BrainSMASH and FDR to anticipate methods questions.
-->


---
layout: default
transition: slow-fade
---

# Convergence with cortical hierarchies

🧩 Colocating with established hierarchies across modalities

<SlideImage v-click="1" src="./assets/cluster_convergence.webp" :cx="50" :cy="57" :w="44" :h="63" />

<myFooter />

<!--
The thickness growth gradients colocate with previously established cortical hierarchies spanning several modalities. Each TGG anchors a distinct cluster: TGG1 with mean cortical thickness, the sensorimotor-association axis, functional and gene-expression gradients; TGG2 with the aging thickness decline and its own functional and transcriptional partners; and TGG3 with developmental cortical pruning and gene-expression component 3. The convergence of normative, anatomical, functional, genetic and diffusion maps within each cluster suggests these are genuine organisational axes of cortical biology, not just statistical decompositions.
-->


---
layout: default
transition: slow-fade
---

# Normative retrogenesis

🔄 Development vs. aging

<ul class="text-5" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <BulletItem v-click="1" :hide-arrow-at="2">
    The cortical rates of normative thickness change <b>reverse patterns</b> in development vs. aging
  </BulletItem>
</ul>

<SlideImage v-click="[2,3]" src="./assets/retrogenesis.webp" :cx="50" :cy="57" :w="28" :h="49" />

<SlideText :appear-at="2" :disappear-at="3" :cx="50" :cy="86" :w="84" :h="12">
  <p class="text-5 text-center text-primary">Regions most <b>stable in development</b> are amongst those <b>steeply declining in aging</b>.</p>
</SlideText>

<SlideImage v-click="3" src="./assets/normative_rate_comparison.webp" :cx="50" :cy="52" :w="88" :h="55" />

<SlideText :appear-at="3" :cx="50" :cy="86" :w="88" :h="12">
  <p class="text-5 text-center text-primary"><b>TGG3</b> captures the aspects of development that reverse in aging.</p>
</SlideText>

<myFooter />

<!--
One striking result ties this together: the cortical rates of normative thickness change reverse between development and aging. The developmental cortical pruning map and the aging thickness decline map are anticorrelated (r = -0.43, p_spin = 0.017). In other words, the regions most stable during development are amongst those declining most steeply in aging. Pause briefly here. This is a normative, lifespan-wide expression of the retrogenesis hypothesis, and points to gene-expression patterns that may underlie the asymmetry. Land this firmly, don't rush.
-->


---
layout: default
transition: slow-fade
---

# Personalised normative assessment

🔎 High-resolution individual mapping

<ul class="text-5" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <BulletItem v-click="1" :hide-arrow-at="2">
    SNM enables mapping individualized vertex-resolution normative assessments.
  </BulletItem>
</ul>

<SlideImage v-click="2" src="./assets/personalized.webp" :cx="50" :cy="58" :w="92" :h="32.9" />

<myFooter />

<!--
Everything so far has been about the normative population. The same model turned on a single person is where it becomes clinically useful. Take one individual's thickness map, smooth it into the mode basis, supply their sex, age and scanner batch, and the model returns a vertex-resolution z-score map and a centile map for that person. No new fitting, no predefined region of interest. This is the personalised output that the rest of this section builds on.
-->


---
layout: default
transition: slow-fade
---

# Clinical application in Alzheimer's disease

💿 Transfer learning

<ul class="text-5" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <BulletItem v-click="1" :hide-arrow-at="2">
    Apply the <b>pre-trained</b> SNM to a new clinical dataset it has never seen.
  </BulletItem>
  <BulletItem v-click="2" :hide-arrow-at="3">
    Transfer learning: <b>freeze</b> age & sex effects, <b>fine-tune</b> only the site effects for harmonisation.
  </BulletItem>
  <BulletItem v-click="3">
    MACC Harmonisation Dataset: healthy controls (HC), mild cognitive impairment (MCI), and Alzheimer's disease (AD).
  </BulletItem>
</ul>

<SlideImage v-click="[2,3]" src="./assets/transfer.webp" :cx="50" :cy="58" :w="78" :h="29.6" />

<myFooter />

<!--
To use the model clinically we need it to work on a dataset it was never trained on. That is a harmonisation problem, not a re-fitting problem, so we solve it with transfer learning. The age and sex parameters carry the normative biology and stay frozen. Only the batch terms, the site and scanner effects, are fine-tuned on the new cohort. The clinical data here is the MACC Harmonisation Dataset from Singapore, spanning healthy controls, mild cognitive impairment, and Alzheimer's disease. So the normative reference comes from 78,405 scans, and only the scanner calibration is learned locally.
-->


---
layout: default
transition: slow-fade
---

# Clinical application in Alzheimer's disease

👥 Population-level findings

<ul class="text-5" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <BulletItem v-click="1" :hide-arrow-at="2">
    Normative deviations recover the <b>cortical correlates of cognitive impairment</b>.
  </BulletItem>
</ul>

<SlideImage v-click="2" src="./assets/group-level.webp" :cx="50" :cy="58" :w="92" :h="37.7" />

<myFooter />

<!--
First the sanity check at group level. Panel A contrasts normative deviations between healthy controls and Alzheimer's disease, and recovers the expected temporal and parietal pattern of atrophy. Panel B shows that the deviations track cognitive ability continuously rather than only separating diagnostic labels. Panel C makes the clinical point most directly: the count of extremely thin vertices in an individual correlates with their MMSE at r = -0.45, and that association is robust across a wide range of thresholds for what counts as extreme. So the personalised maps carry real cognitive signal.
-->


---
layout: default
transition: slow-fade
---

# Clinical application in Alzheimer's disease

👤 Individual-level assessments

<ul class="text-5" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <BulletItem v-click="1" :hide-arrow-at="2">
    Patients matched on age, sex, diagnosis and MMSE can carry <b>entirely different</b> atrophy patterns.
  </BulletItem>
</ul>

<SlideImage v-click="2" src="./assets/individual.webp" :cx="50" :cy="60" :w="90" :h="41.0" />

<myFooter />

<!--
Group averages hide the thing clinicians actually care about. Here are two patients from the cohort matched on almost everything that a case-control design would control for: both female, both around seventy, both diagnosed with Alzheimer's disease, near-identical MMSE, and near-identical counts of extremely thin vertices. Their z-score maps are barely correlated. One shows predominantly lateral temporal and parietal thinning, the other a different distribution entirely. The personalised atrophy report on the right is what this enables, projected onto the surface and into the volume for that individual. Same label, same severity score, different brain.
-->


---
layout: default
transition: slow-fade
---

# Clinical application in Alzheimer's disease

🗺️ Mapping individual heterogeneity

<ul class="absolute text-5" v-click="[1,6]" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <BulletItem v-click="[1,6]">Hypothetical patterns of inter-individual variability</BulletItem>
</ul>

<ul class="absolute text-5" v-click="[6,7]" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <BulletItem v-click="[6,7]">Empirical variability in the clinical data</BulletItem>
</ul>

<ul class="absolute text-5" v-click="[7,12]" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
  <BulletItem v-click="[7,12]"><b>Heterogeneity landscape</b> in AD</BulletItem>
</ul>

<!-- Each figure takes the stage, then shrinks to the left rail (cx 23, cy 55)
     and dims to 40% as the next one arrives, so it stays as context. One
     containerStates entry per figure does the move, resize and fade together;
     do not add clickStates here, it fights containerStates. -->

<SlideImage v-click="[1,7]" src="./assets/variability.webp"
  :cx="58" :cy="60" :w="53" :h="55.4"
  :containerStates="{ 6: { cx: 23, cy: 55, w: 30, h: 30.9, opacity: 0.4 } }" />

<SlideImage v-click="[6,12]" src="./assets/empirical.webp"
  :cx="62" :cy="56" :w="35.0" :h="70"
  :containerStates="{ 7: { cx: 23, cy: 55, w: 20, h: 40.0, opacity: 0.4 } }" />

<SlideImage v-click="[7,12]" src="./assets/heterogeneity.webp" :cx="64" :cy="55" :w="49.56" :h="70" />

<SlideImage v-click="12" src="./assets/landscape.webp" :cx="50" :cy="55" :w="68" :h="60" />


<SlideHighlight v-click="[2, 6]"
  :click-2="{ x0: 0.31, y0: 0.35, x1: 0.456, y1: 0.82 }"
  :click-3="{ x0: 0.453, y0: 0.35, x1: 0.583, y1: 0.82 }"
  :click-4="{ x0: 0.583, y0: 0.35, x1: 0.708, y1: 0.82 }"
  :click-5="{ x0: 0.708, y0: 0.35, x1: 0.838, y1: 0.82 }"
/>

<SlideHighlight v-click="[8, 12]"
  :click-8="{ x0: 0.496, y0: 0.205, x1: 0.77, y1: 0.69 }"
  :click-9="{ x0: 0.77, y0: 0.19, x1: 0.89, y1: 0.9 }"
  :click-10="{ x0: 0.39, y0: 0.19, x1: 0.498, y1: 0.69 }"
  :click-11="{ x0: 0.39, y0: 0.68, x1: 0.77, y1: 0.905 }"
/>

<myFooter />

<!--
So how do we describe that heterogeneity rather than just noting it? Start with the hypothetical: patients could cluster into discrete subtypes, or spread continuously, or overlap entirely with controls. The empirical answer, from the deviation maps themselves, is the middle panel. Embedding every individual's deviation map gives a landscape. Each dot is one person, positioned by the shape of their atrophy rather than its severity. The teal circles show that nearby individuals share an average deviation pattern, and the purple traces show single individuals. The three density panels along the bottom are the key result: healthy controls, mild cognitive impairment and Alzheimer's disease occupy overlapping regions of the same continuous landscape, with the centre of mass shifting rather than separating. Diagnosis moves you through the space, it does not place you in a distinct cluster. And because the space is continuous and decodable, any coordinate can be read back out as an average deviation map, which is what the final panel shows.
-->


---
layout: default
transition: slow-fade
---

# Take-home messages

🎯 Conclusions

<div class="w-[76%]">
  <ul class="text-5" v-motion:initial="{ x: -20 }":enter="{ x: -20 }">
    <BulletItem v-click="1" :hide-arrow-at="2">
      <b>SNM</b> makes lifespan vertex-resolution brain charting tractable
    </BulletItem>
    <BulletItem v-click="2" :hide-arrow-at="3">
      Thickness change resolves into <b>three growth gradients</b> (TGG1 to TGG3)
    </BulletItem>
    <BulletItem v-click="3" :hide-arrow-at="4">
      Each gradient recapitulates <b>established cortical hierarchies</b>: function, genetics, and cytoarchitecture
    </BulletItem>
    <BulletItem v-click="4">
      <span class="text-orange-500 font-bold">Development and aging are coupled by a normative <span class="italic">retrogenesis</span></span>
    </BulletItem>
  </ul>
</div>

<SlideImage v-click="1" src="./assets/tgg_components.webp" :cx="82" :cy="52" :w="19" :h="81" :x0="0" :x1="0.21" :y0="0" :y1="1" />

<myFooter />

<!--
To wrap up the findings. First, Spectral Normative Modelling makes vertex-resolution normative inference tractable and spatially aware across the entire lifespan. Second, when we decompose those lifespan trajectories, cortical thickness change resolves into just three growth gradients that together explain over ninety percent of the variance. Third, each gradient recapitulates established organisational hierarchies of the cortex, spanning function, gene expression and laminar cytoarchitecture, so these are genuine biological axes rather than statistical artefacts. And finally, development and aging are coupled: the regions most stable in development are those declining most steeply in aging, a normative, lifespan-wide expression of retrogenesis.
-->


---
layout: default
transition: slow-fade
---

# Code & Data Availability

⚡ Openly available resources

<SlideImage v-click="1" src="./assets/SpectraNorm.webp" :cx="20" :cy="33" :w="15" :h="24" />
<SlideImage v-click="1" src="./assets/spectranormQR.png" :cx="20" :cy="63" :w="25" :h="40" />
<SlideText :appear-at="1" :cx="20" :cy="95" :w="20" :h="25">
  <p class="text-5 text-center">Python Package</p>
</SlideText>

<SlideImage v-click="2" src="./assets/repoQR.png" :cx="50" :cy="63" :w="25" :h="40" />
<SlideText :appear-at="2" :cx="50" :cy="95" :w="20" :h="25">
  <p class="text-5 text-center">GitHub Repository</p>
</SlideText>

<SlideImage v-click="3" src="./assets/preprintQR.png" :cx="80" :cy="63" :w="25" :h="40" />
<SlideText :appear-at="3" :cx="80" :cy="95" :w="20" :h="25">
  <p class="text-5 text-center">Preprint</p>
</SlideText>

<myFooter />

<!--
To summarise before closing: SNM lets us decompose lifespan cortical thickness into three interpretable, biologically grounded gradients: stable organisation, aging-related thinning, and developmental pruning. The latter two are anticorrelated in a way that supports retrogenesis at the gradient level. Full poster, code and details are at these QR codes: the SpectraNorm Python package, the GitHub repository, and the preprint.
-->

---
layout: default
transition: fade-out
---

# Acknowledgements

<div v-click="[1,2]" class="absolute top-0 left-0 w-full h-full" v-motion :initial="{ scale : 0.1, y : 20, x : -200}" :enter="{ scale : 0.75, y : 20, x : -200}" :leave="{ scale : 0.1, y : 20, x : -200}">
  <img src="./assets/brainnet.webp" class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-170" style="filter: drop-shadow(0 0 5px rgba(158, 228, 228, 0.8));">

  <img src="./assets/andrew-zalesky.webp" class="absolute left-136 top-11 rounded-full w-27 object-cover border-4 border-gray-400 bg-cyan-400 shadow-lg">
  <img src="./assets/thomas-yeo.webp" class="absolute left-59 top-26 rounded-full w-20 object-cover border-4 border-gray-400 bg-lime-400 shadow-lg">
  <img src="./assets/Maria-Di-Biase.webp" class="absolute left-96 top-6 rounded-full w-20 object-cover border-4 border-gray-400 bg-lime-400 shadow-lg">
  <img src="./assets/Helen-Zhou.webp" class="absolute left-91.5 top-36.5 rounded-full w-20 object-cover border-4 border-gray-400 bg-lime-400 shadow-lg">
  <img src="./assets/Christopher-Chen.webp" class="absolute left-53 top-75 rounded-full w-20 object-cover border-4 border-gray-400 bg-amber-400 shadow-lg">
  <img src="./assets/Richard-Bethlehem.webp" class="absolute left-136 top-75.2 rounded-full w-20 object-cover border-4 border-gray-400 bg-violet-300 shadow-lg">
  <img src="./assets/aihuiping.webp" class="absolute left-98 top-88 rounded-full w-17 object-cover border-4 border-gray-400 bg-violet-300 shadow-lg">
  <img src="./assets/Jakob.webp" class="absolute left-171 top-27 rounded-full w-18 object-cover border-4 border-gray-400 bg-violet-300 shadow-lg">
  <img src="./assets/dimitri.webp" class="absolute left-125.5 top-56.2 rounded-full w-16 object-cover border-4 border-gray-400 bg-violet-300 shadow-lg">
  <img src="./assets/aaron.webp" class="absolute left-148 top-45 rounded-full w-21 object-cover border-4 border-gray-400 bg-violet-300 shadow-lg">
  <img src="./assets/hamid.webp" class="absolute left-177 top-64 rounded-full w-15 object-cover border-4 border-gray-400 bg-violet-300 shadow-lg">
  <img src="./assets/rob.webp" class="absolute left-47 top-55 rounded-full w-15 object-cover border-4 border-gray-400 bg-violet-300 shadow-lg">
  <img src="./assets/hongwei.webp" class="absolute left-95 top-65 rounded-full w-15 object-cover border-4 border-gray-400 bg-violet-300 shadow-lg">
  <img src="./assets/vanessa.webp" class="absolute left-119 top-30 rounded-full w-14 object-cover border-4 border-gray-400 bg-violet-300 shadow-lg">
  <img src="./assets/niousha.webp" class="absolute left-76 top-89 rounded-full w-16 object-cover border-4 border-gray-400 bg-violet-300 shadow-lg">
  <img src="./assets/tianfang.avif" class="absolute left-83.5 top-115 rounded-full w-16 object-cover border-4 border-gray-400 bg-violet-300 shadow-lg">
  <img src="./assets/shaoshi.webp" class="absolute left-78 top-12 rounded-full w-13 object-cover border-4 border-gray-400 bg-violet-300 shadow-lg">
  <img src="./assets/yichi.webp" class="absolute left-68 top-67 rounded-full w-11 object-cover border-4 border-gray-400 bg-violet-300 shadow-lg">

</div>

<div v-click="[1,2]" class="absolute top-[12%] right-[1%] w-[42%] flex flex-col gap-5 text-left" v-motion :initial="{ opacity: 0, x: 60 }" :enter="{ opacity: 1, x: 0 }" :leave="{ opacity: 0, x: 60 }">
<div class="flex flex-col gap-2.5">
<div>
<div class="text-sm font-bold text-orange-500">National University of Singapore</div>
<div class="text-xs text-primary leading-snug"><b>B.T. Thomas Yeo</b>, Christopher Chen, Woon-Puay Koh, Aihuiping Xue, Shaoshi Zhang, Joanna Chong, Zhang Yichi, Eric Ng, Teng Yinghui, Juan Helen Zhou, Ai Peng Tan, Hongwei Yan, Chen Zhang, Tian Fang, Niousha Dehestani, Ji Fang, Xing Qian</div>
</div>
<div class="grid grid-cols-2 gap-x-4 gap-y-2">
<div><div class="text-sm font-bold text-orange-500">University of Melbourne</div><div class="text-xs text-primary leading-snug"><b>Andrew Zalesky</b>, Maria Di Biase, Vanessa Cropley</div></div>
<div><div class="text-sm font-bold text-orange-500">NUHS</div><div class="text-xs text-primary leading-snug">Yap Seng Chong, N. Venketasubramanian, Eddie Chong</div></div>
<div><div class="text-sm font-bold text-orange-500">CHOP</div><div class="text-xs text-primary leading-snug">Aaron Alexander-Bloch, Jakob Seidlitz</div></div>
<div><div class="text-sm font-bold text-orange-500">EPFL</div><div class="text-xs text-primary leading-snug">Dimitri Van De Ville, Hamid Behjat</div></div>
<div><div class="text-sm font-bold text-orange-500">Cambridge</div><div class="text-xs text-primary leading-snug">Richard Bethlehem</div></div>
<div><div class="text-sm font-bold text-orange-500">Florey</div><div class="text-xs text-primary leading-snug">Robert E. Smith</div></div>
</div>
</div>
<div class="flex flex-col items-center gap-3 mt-2">
<div class="flex justify-center items-center gap-x-6">
<img src="./assets/logo_nus.webp" class="h-10 w-auto object-contain">
<img src="./assets/logo_melb.webp" class="h-[42px] w-auto object-contain">
</div>
<div class="flex justify-center items-center gap-x-6">
<img src="./assets/logo_camb.webp" class="h-[23px] w-auto object-contain">
<img src="./assets/logo_chop.webp" class="h-8 w-auto object-contain">
</div>
<div class="flex justify-center items-center gap-x-6">
<img src="./assets/logo_nuhs.webp" class="h-10 w-auto object-contain">
<img src="./assets/logo_florey.webp" class="h-8 w-auto object-contain">
<img src="./assets/logo_epfl.webp" class="h-[21px] w-auto object-contain">
</div>
</div>
</div>


<img src="./assets/logo_nmrc.webp" v-click="[1,2]" class="absolute h-[47px] w-auto" style="left: 45%; top: 82%; transform: translate(-50%, -50%);" v-motion :initial="{ opacity: 0 }" :enter="{ opacity: 1 }" :leave="{ opacity: 0 }">

<div class="absolute top-[42%] left-0 w-[58%] text-primary font-size-20 text-center" v-click="2" v-motion :initial="{ scale: 0.1 }" :enter="{ scale: 1 }" :leave="{ scale: 0.1 }">
  Thank You! <br/>
</div>

<div class="absolute" style="left: 68%; top: 50%; transform: translate(-50%, -50%);" v-click="2">
<img src="./assets/qr_oral.png" class="h-60 w-60 rounded shadow-lg" v-motion :initial="{ opacity: 0, scale: 0.6 }" :enter="{ opacity: 1, scale: 1 }" :leave="{ opacity: 0, scale: 0.6 }">
</div>
<div class="absolute text-center" style="left: 68%; top: 74%; transform: translateX(-50%);" v-click="2">
<div class="text-3 text-teal-600" v-motion :initial="{ opacity: 0 }" :enter="{ opacity: 1 }" :leave="{ opacity: 0 }">sina-mansour.github.io/AP_CCN_2026_oral</div>
</div>

<myFooter />

<!--
Huge thanks to my collaborators at NUS and Melbourne, particularly Thomas Yeo and Andrew Zalesky, and to the Lifespan Brain Chart Consortium for making this scale of analysis possible. Happy to take questions.
-->
