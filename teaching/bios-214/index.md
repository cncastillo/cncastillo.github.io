---
layout: course
course_data: bios-214
order: 1
image: /assets/images/bios-214-course.png
image_alt: Illustration of a student developing an MRI sequence at a computer showing scanner and heart images.
permalink: /teaching/bios-214/
sections:
  - label: Syllabus (PDF) ↓
    href: /assets/teaching/bios-214-syllabus.pdf
    download: BIOS-214-syllabus.pdf
  - label: Overview
    href: "#overview"
  - label: Learning goals
    href: "#learning-goals"
  - label: Schedule & materials
    href: "#schedule"
  - label: Before the first class
    href: "#setup"
  - label: Canvas
    href: "#canvas"
---

{% assign course = site.data[page.course_data] %}

<div class="course-intro-grid" markdown="1">
<section aria-labelledby="overview" markdown="1">

## Overview

{% include bios-214-overview.md %}

</section>
<section aria-labelledby="learning-goals" markdown="1">

## Learning goals

{% include bios-214-learning-goals.md %}

</section>
</div>

## Schedule & materials {#schedule}

<p class="schedule-updated">Last updated: {{ course.last_updated }}</p>

<p>
  <a href="https://github.com/cncastillo/bios-214">
    <img src="https://img.shields.io/badge/BIOS%20214-materials-lightgrey?logo=github&amp;logoColor=white&amp;labelColor=181717" alt="Course materials on GitHub" title="Course materials on GitHub" height="20">
  </a>
  <a href="https://www.youtube.com/playlist?list=PLF_yz5Cri1V4">
    <img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fcncastillo%2Fbios-214%2Fbadges%2Fyoutube-views.json&amp;logo=youtube&amp;logoColor=white&amp;label=BIOS%20214&amp;labelColor=FF0000&amp;color=lightgrey" alt="Lifetime lecture views" title="Lifetime lecture views" height="20">
  </a>
</p>

<p>
  <a href="{{ '/bios-214/lecture/' | relative_url }}">Lecture slides</a> ·
  <a href="https://www.youtube.com/playlist?list=PLF_yz5Cri1V4">Lecture videos</a> ·
  <a href="{{ '/bios-214/lab/' | relative_url }}">Laboratory activities</a>
</p>

{% include bios-214-materials.html %}

{% include bios-214-classroom.md %}

<img src="/assets/icons/lecture.svg" class="course-icon" alt="" width="14" height="14"> **Lecture:** {{ course.lecture_time }}<br>
<img src="/assets/icons/lab.svg" class="course-icon" alt="" width="14" height="14"> **Lab:** {{ course.lab_time }}

<img src="/assets/icons/scanner.svg" class="course-icon" alt="" width="14" height="14"> **Friday scanning:** After the lecture, we’ll head to {{ course.scanner }} in the {{ course.scanner_location }}.

## Before the first class {#setup}

{% include bios-214-setup.md %}

## Canvas

Enrolled students can access [{{ course.code }} on Canvas]({{ course.canvas }}) for announcements, submissions, grades, and any restricted material.
