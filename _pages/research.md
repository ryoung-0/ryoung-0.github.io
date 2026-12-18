---
layout: single
title: "Research"
permalink: /research/
author_profile: true
redirect_from:
  - /publications/
---

{% include base_path %}

For the most up-to-date list of my work, see my [Google Scholar]({{ site.author.googlescholar }}) profile.

## Selected Publications

<div class="research-item">
  <div class="research-item__media">
    <a href="{{ base_path }}/images/pmp_figs/pmp_method.png"><img src="{{ base_path }}/images/pmp_figs/pmp_method.png" alt="Extremal and locally optimal trajectories computed with Pontryagin's Maximum Principle in a shear flow of increasing strength, with the corresponding final-condition fields"></a>
  </div>
  <div class="research-item__body">
    <h3>Energy-optimal trajectory planning with Pontryagin's Maximum Principle</h3>
    <p>Computing continuous energy-optimal trajectories through realistic, time-varying ocean currents is usually framed as a PDE problem, which is expensive to solve. Using Pontryagin's Maximum Principle, I recast it as a two-point boundary value problem for ODEs and solve it with a simple shooting method. In a multi-day transit through the Southern California Bight, energy-optimal paths save over 20% compared to a straight-line transit. Near Ram Head, USVI, energy use varies by up to 50% across a 6-hour launch window because of energetic tidal vortices. Both case studies map the time–energy trade-off for AUVs with nominal speeds from 0.25 to 2.0 m/s.</p>
    <p class="research-item__cite"><strong>R. Young</strong>, F. H. Akins, S. T. Merrifield. <em>IEEE Journal of Oceanic Engineering</em>, 2026.</p>
    <p class="research-item__links"><a href="https://doi.org/10.1109/JOE.2026.3692006">[Paper]</a></p>
  </div>
</div>

<div class="research-item">
  <div class="research-item__media">
    <a href="{{ base_path }}/images/research/depth_seeking.png"><img src="{{ base_path }}/images/research/depth_seeking.png" alt="AUV depth profiles over an energy-cost field for constant-depth, plus-or-minus 10 m sensing, and full-depth sensing behaviors"></a>
  </div>
  <div class="research-item__body">
    <h3>Greedy depth-seeking for energy-efficient AUV transits</h3>
    <p>Ocean currents often vary strongly with depth. This work presents an onboard behavior that makes greedy depth decisions to exploit those vertical gradients, using only information a vehicle can realistically sense and process on board. I simulated two years of transits through a tidally resolving circulation model of the Southern California Bight. The behavior saves 3–10% of energy compared to fixed-depth transits, and a reduced-order analysis shows that the optimal depth choices oscillate with the region's dominant tidal constituents. This method has since been extended and tested on board a REMUS 100 AUV (<a href="https://doi.org/10.1109/OCEANS55160.2024.10754212">Kwan et al., 2024</a>).</p>
    <p class="research-item__cite"><strong>R. Young</strong>, S. T. Merrifield, M. Anderson, M. Mazloff, E. Terrill. <em>IEEE Journal of Oceanic Engineering</em>, 2024.</p>
    <p class="research-item__links"><a href="https://doi.org/10.1109/JOE.2024.3429610">[Paper]</a></p>
  </div>
</div>

<div class="research-item">
  <div class="research-item__media">
    <a href="{{ base_path }}/images/research/wave_glider_inference.png"><img src="{{ base_path }}/images/research/wave_glider_inference.png" alt="Condition number of the inference problem as a function of transect geometry with example track geometries, above a time series of inferred eastern surface currents compared to mooring and HF radar observations"></a>
  </div>
  <div class="research-item__body">
    <h3>Surface current inference from USV navigation geometry</h3>
    <p>Autonomous surface vehicles can serve as their own current sensors. This work infers the surface current vector and the propulsive speed of a Wave Glider using only GPS-derived speed over ground from three or more transects in different directions. An error analysis shows how transect geometry controls the accuracy of the inferred currents. In a one-week deployment off Southern California, the estimates were compared against a mooring-mounted ADCP and HF radar.</p>
    <p class="research-item__cite"><strong>R. Young</strong>, S. T. Merrifield, M. Anderson, E. Terrill. <em>OCEANS 2021: San Diego–Porto</em>.</p>
    <p class="research-item__links"><a href="https://doi.org/10.23919/OCEANS44145.2021.9705780">[Paper]</a></p>
  </div>
</div>

## Journal Articles

<ol class="pub-list" reversed>
  <li><strong>R. Young</strong>, F. H. Akins, S. T. Merrifield. Energy-Optimal Trajectory Planning for Autonomous Underwater Vehicles Using Pontryagin's Maximum Principle. <em>IEEE Journal of Oceanic Engineering</em>, 2026. <a href="https://doi.org/10.1109/JOE.2026.3692006">[DOI]</a></li>
  <li>M. Siegelman, W. O'Reilly, J. Becker, C. Olfe, <strong>R. Young</strong>, P. L. Colin, E. Terrill, S. T. Merrifield. Spectral Refraction Modeling of Waves around the Steep Reef at Palau. <em>Journal of Geophysical Research: Oceans</em>, 2025. <a href="https://doi.org/10.1029/2025JC022391">[DOI]</a></li>
  <li><strong>R. Young</strong>, S. T. Merrifield, M. Anderson, M. Mazloff, E. Terrill. A Greedy Depth-Seeking Behavior for Energy-Efficient Transits by an Autonomous Underwater Vehicle. <em>IEEE Journal of Oceanic Engineering</em>, 2024. <a href="https://doi.org/10.1109/JOE.2024.3429610">[DOI]</a></li>
  <li>S. T. Merrifield, S. Celona, R. A. McCarthy, A. Pietruszka, H. Batchelor, R. Hess, A. Nager, <strong>R. Young</strong>, K. Sadorf, L. A. Levin, D. L. Valentine, J. E. Conrad, E. J. Terrill. Wide-Area Debris Field and Seabed Characterization of a Deep Ocean Dump Site Surveyed by Autonomous Underwater Vehicles. <em>Environmental Science &amp; Technology</em>, 2023. <a href="https://doi.org/10.1021/acs.est.3c01256">[DOI]</a></li>
</ol>

## Conference Papers

<ol class="pub-list" reversed>
  <li>M. Anderson, A. Nager, S. T. Merrifield, E. Terrill, <strong>R. Young</strong>, J. Chang. Analysis and Test of an Optimal Propeller Speed Schedule to Reduce AUV Energy Consumption. <em>OCEANS 2025: Brest</em>. <a href="https://doi.org/10.1109/OCEANS58557.2025.11104601">[DOI]</a></li>
  <li>T. Kwan, <strong>R. Young</strong>, A. Nager, M. Anderson, E. Terrill, S. T. Merrifield. Chasing Currents: Onboard Depth Optimization for AUV Energy Savings. <em>OCEANS 2024: Halifax</em>. <a href="https://doi.org/10.1109/OCEANS55160.2024.10754212">[DOI]</a></li>
  <li><strong>R. Young</strong>, S. T. Merrifield, M. Anderson, E. Terrill. A Simulation Framework for Environmentally-Aware Autonomous Underwater Vehicle (AUV) Mission Planning and Algorithm Development. <em>OCEANS 2023: MTS/IEEE U.S. Gulf Coast</em>. <a href="https://doi.org/10.23919/OCEANS52994.2023.10337130">[DOI]</a></li>
  <li>J. Chang, M. Anderson, S. T. Merrifield, A. Nager, R. Hess, <strong>R. Young</strong>, S. Kitchen, E. Terrill. Power Efficiency Autonomy for Long Duration AUV Operation. <em>2022 IEEE/OES Autonomous Underwater Vehicles Symposium (AUV)</em>. <a href="https://doi.org/10.1109/AUV53081.2022.9965807">[DOI]</a></li>
  <li><strong>R. Young</strong>, S. T. Merrifield, M. Anderson, E. Terrill. USV Navigation Geometry for Surface Current Inference. <em>OCEANS 2021: San Diego–Porto</em>. <a href="https://doi.org/10.23919/OCEANS44145.2021.9705780">[DOI]</a></li>
  <li>A. Amador, S. T. Merrifield, R. A. McCarthy, <strong>R. Young</strong>, E. Terrill. Wave Glider Speed Model for Real-time Motion Planning. <em>OCEANS 2021: San Diego–Porto</em>. <a href="https://doi.org/10.23919/OCEANS44145.2021.9705782">[DOI]</a></li>
  <li>S. T. Merrifield, J. Shapiro, <strong>R. Young</strong>, L. St. Laurent, H. Simmons, M. Otero, J. Hazard, E. Walsh, G. Gesiriech, E. Terrill. Autonomy System for USV/UUV Coordinated Sampling. <em>OCEANS 2019 MTS/IEEE Seattle</em>. <a href="https://doi.org/10.23919/OCEANS40490.2019.8962555">[DOI]</a></li>
</ol>
