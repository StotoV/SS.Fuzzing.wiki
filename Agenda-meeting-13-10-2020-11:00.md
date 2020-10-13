# Agenda
* First impression fuzzers
* Methodical approach

# Minutes
## Deadline project
**30-11-2020**

## First impression fuzzers
### Zzuf
Looks like it's working but not tried yet due to no Dockerfile

### Radamza
**Vincent** is going to use Radamza with **Zoe**

### AFL
AFL's speed is not too bad in dumb mode. Smart mode is not yet working as it has to be compiled with the compiler of AFL.

## Previous experiences
Zoe has already done the course, here come some tips:
* Did not get results
* AFL took reeealy long

## Feedback prof
"Looks like a fine case study. There should be plenty that can go wrong in this application. But one thing to check: does mpv have options to process input without rendering it? (Ie without firing up a window displaying the file) because  if you have to watch a movie for each input fuzzing will be slow.
I see the code uses FFmpeg. When choosing which kind of inputs to fuzz, among the variety of formats supported, it might be best to choose one for which this application does not simply forwards inputs to FFmpeg, because for those fuzzing FFmpeg directly, without mpv as wrapper, might be simpler."

Tom has experienced that rendering movies is not necessary with AFL.

We want to limit ourselfs to one file format. We need to figure out what format (images are also possible). **Bart** takes up this task.

## How to set up the fuzzers
Create Makefile with build, run and clean.
Each fuzzer in a different branch

## Goals or next meeting
All fuzzers working with preliminary results

## Next meeting
**20-10-2020 11:00**

## Tasks
**Zoe** (deadline next meeting) take a look at previous project and why it went wrong.

**Bart** (deadline next meeting) find out what fileformats to use so we can fuzz the actual application instead of FFmpeg
