---
type: work
title: Research Assistant
start_date: 2026-01-01
end_date: Present
company: ENGRAFT Lab, University of Florida
location: Gainesville, FL
---

# Research Assistant
I joined the ENGRAFT research lab in the Spring of my Freshman year as a paid research assistant funded by the ASTS Socioeconomic and Racial Disparities (SERD) grant. My primary goal was to help extract insights from a corpus of over 900,000 electronic health record (EHR) notes to assist with research related to finding and validating stigmatizing language in these notes.

When I started off in this lab, my first assigned task was learning to work with Protected Health Information (PHI) and the stringent guidelines associated with this type of information. Given that modern technologies like LLM were getting very good at this time, it was very interesting learning to work with these more modern technologies in a more safe manner. For instance, I had to figure out how to run local LLMs on the lab's hardware to utilize them.

Before using LLMs for extraction, we decided that I should first see what patterns I could notice and utilize before using these LLMs. Because of this, the first abstract I worked on as a part of this lab was related to extracting social determinants of health from EHR notes ([Read more](./extracting_structural_financial_concepts_from_unstructured_clinical_notes_in_patients_evaluated_for_liver_transplant/main.md)).

Since then, I have helped to build extraction pipelines for 13+ quantitative & qualitative factors related to patients (ex. Estimated Income, Patient Transplant Date). These pipelines mostly used basic heuristics like Regex pattern matching and standardization techniques like unsupervised clustering for grouping together unstructured responses into discrete categories we can record.

Though most of the factors did not utilize LLMs, we did utilize them for extracting patients insurances from clinical notes and patient incomes as these are mentioned in a manner that is not uniform. Doing this involved us building LLM systems which we could trust. One of the ways we ensured we could trust our LLM systems is by creating validation sets through manual annotation and designing a benchmark for a factor we had already extracted using heuristics. Using this benchmark and our validation sets, we built out extraction graphs using Langchain and Pydantic to ensure structured output. We found that creating our own custom reasoning graphs for extracting certain factors yielded significantly better results than just extracting that information using single-shot prompts or prompts with examples.

We are still continueing to do research into correllating these factors with outcomes and improving our utilization of them with effective methodologies that are verifiable.
