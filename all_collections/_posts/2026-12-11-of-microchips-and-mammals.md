---
layout: post
title: "Of Microchips and Mammals (Bsides London 2023)"
date: 2026-12-11 12:44:00 +0000
categories: blog
hook: "Reverse Engineering FDX-B Microchips"
---

<video width="800" controls>
  <source src="/assets/microchips-mammals/Of-Microchips-and-Mammals.mp4">
  <track
    label="English"
    kind="subtitles"
    srclang="en"
    src="/assets/microchips-mammals/captions.vtt"
    default />
</video>

## Transcript:

Hi everyone, I just want to say thank you for coming to my talk titled 'of
Microchips and Mammals' - point to anyone who got the Steinbeck reference there.
I'm going to skip a 'whoami' because it's gonna cut the time pretty short and
I'm just going to jump straight into it.

So I'm sure at this point the Flipper Zero needs no introduction but just in
case, it's this little gadget that I'm holding here. It comes packed with
various technologies to interface with all sorts: SubGHz radio; infrared
blaster, I guess; bluetooth (hopefully you all managed to avoid that
Bluetooth spam attack.) The one that really caught my eye was the RFID reader,
writer, emulator. So I was looking through the extra actions in the RFID menu
and I noticed this feature here - the ASK, and the animal bit really caught my
eye because if there's one thing I love more than hacking, it's animals. I knew
as soon as I gave a talk about pet microchips, I knew this is what people would
really come to see, so here are some of the various animals that take up way too
much of my time.

I had a hunch that this ASK feature was to do with microchips so armed with my
Flipper Zero in one hand and some dog treats in the other, I called my dog over
and I tried giving it a scan - and sure enough I got a read. So I was now
looking at my pet's microchip. So let's go over what information we have
available.

At the very top we've got FDX-B, so that's the protocol that it uses, then got
a load of hex. We've got an ID - and I'm going to kind of run through this talk
as I knew at the time - so I was guessing that this was probably the bit that
would be useful to the vet.

We have confirmation that my dog is, in fact, an animal. And then we have the
very descriptively named 'bits' - and these are all 0 so there's not really
much we can glean from this. And don't worry I haven't used - this isn't my
dog's actual microchip it's a randomly generated one - I'm not going to doxx
myself on my first con talk.

So now that I've read the microchip I wanted to have a backup of it just in
case. I copied the file over to my computer, but when I used 'cat' to open the
file (and pun not intended there, but very much enjoyed) I noticed that none of
the actual information was there. I've not got the actual key - and I'm going
to use 'information' to refer to stuff like the ID and 'data' to refer to the
hex.

So this got me wondering, how is that data converted into the information that
the vet can actually use? First step was doing some research and this was
filled with some highs and lows. The Flipper Zero's firmware is open source but
my C is awful so that really wasn't much help. There is public documentation
for FDX-B, but it didn't really correlate with what I was seeing on the Flipper.
When I looked at all this information I should have been seeing more data than
I actually was so that led me around in circles and again wasn't much help. So
I guess I had to do it the slower, but more fun way, and work it out myself.

So the first step was to establish an upper and a lower bound. I wasn't to make
sure there wasn't any weird inversing or anything like that, so I set
everything to '0' to make sure it all resulted in '0' and it did, then I set
everything to 'F' to give myself the maximum, so I now knew what I was working
between.

I guessed that the different parts of the hex would convert to the different
'parts' of the informnation so for me the next stage was to figure that out and
kind of where that boundary lies. So I walked '1' through each and just made a
note of what was changing. I mention there a 'PITFALL: I forgot how hex works':
I will elaborate on that in just a bit. So evebtually I found the point where
the information changed. It goes from the ID to its prefix so I could focus on
just getting the ID. Time to just work on how that's actually encoded.

Some of the eagle-eyed members of the audience might have noticed this while I
was walking the '1' through, but at that time I wasn;t really focusing on how
the information was changing - just that it was. One of the mistakes that I
made here was that while I was learning binary at school, I only really focused
on most significant bit first, so that's kind of how I was facing this - I was
doing this from the very end there. And you can see it goes from 'F', 'E', 'D',
and it goes '06', '03', '04'. It kind of jumped around so again, I was trying
to sort of work my way through there and it just wasn't clicking. It took me
way too long to try this, but I decided to try it from the other end and this
did help move things forward.

I still wasn't realising why the lowest I could get was 8 but- at first I
considered it maybe just worked at weird intervals, maybe it jumped. but that's
not how binary works so that clearly wasn't right. Then I came to a realisation:
So I mentioned that pitfall earlier about forgetting how hex works, the mistake
was that I kind of forgot that hex can be like a representation of the binary
instead of the actual data itself so when I broke that hex down into the binary
I realised what I wasn't seeing. So, it said that 8 and that's because of those
trailing zeroes we're reading left to right here and obviously 8 in binary is
that '0001' so that's why. So, it seemed counterintuitive but I tried a
different number - a larger number - and hoped to get a lower ID and yeah that
worked, so I did actually manage to get the result that I was looking for -
again seemed counterintuitive but as long as it works. I tested this a few
times with random numbers. I'd generate a random number, convert that into
binary, into hex, and then wrote it to the Flipper and this all seemed to work:
I was getting the same information on the Flipper that I was getting on the
actual... like, the number that I'd generated.

So, now that I figured out that IDs encoding I can move onto that prefix before
it. I started in the same way but I noticed that sometimes when changing the
prefix that ID changed - now remember when I was working out the boundaries I
thought I wasnt meant to be touching that part, so clearly I was missing
something - I had to go back to the drawing board. 

As mentioned, I thought it was that second hex character in that 5th byte where
that prefix ID started, but that wasn't really working out with what I was
seeing. I again broke the hex down into binary to reveal the answer: So in
reality, it's... I didn't really elaborate on this much but the green there is
the ID with the blue being the rest, and that's actually where the boundary
lies. I kind of assumed that it would all fit nicely into the hex, forgetting
that it doesn't have to - of course it can kind of bridge it, work halfway
through. So once I did that I was able to again, generate random numbers, but I
tried larger numbers that would really lead to ones being in that bit, that
sort of gap, where I thought it would be. And again, that all worked, I got
larger numbers all managed to get it correct.

So, I kind of glossed over this because I was just testing, but I'm actually
going to talk about how to decode the information. So, you get the hex and you
break it down, nibble by nibble, into binary as I've done there. Remembering
where the sections between the ID and its prefix lie, you just split it into
those two parts, and then you work out each part and convert it from binary
into decimal. If you're typing it into a calculator (which I would recommend
over doing it by hand) remember that we're reading - most calculators - most
binary calculators - work most to least significant bit, remember we're doing
it the other way around... spent way to long reading it the wrong way, but you
can see here after converting the binary into the decimal we have got the same
numbers: the '589' and the '163', we can see that is actually how that ID works.

So let's go over what we;ve learned so far, kinda recap: The main ID is stored
in the first 38 bits (that's when counting left to right). The next ten bits
are the, as I call 'prefix' - I actually looked this up afterwards (like I say,
kind of working with it as I know it) that's actually a country code or a
manufacturer code - it depends on the kind of laws in the country and the
individual manufacturers, so that's the next ten bits. The binary doesn't have
to- I say 'fit neatly' I guess kind of 'work' neatly? within the hex. Obviously
if you've got a long string of binary like that it can... the different
sections can obviously span the different hex characters. It's too simplistic
to just think that everything is going to fit nicely. And then that hex is a
representation of binary but doesn't mean that... no, sorry, I'm rereading my
notes here... binary can be read either way - right to left is more common but
always good to bear in mind that it doesn't have to work that way so you don't
spend too long trying to hit your head into a brick wall.

So this is the bit that made me really want to give this talk. I've seen online,
some people trying out the Flipper Zero's FDX-B feature and posting about it
and that's great - seeing people experiment with it and playing around is what
made me really want to give this talk. They recognised the risk of posting the
ID, so they've redacted it, sort of like I've done here. But remember though as
we've just learned the ID is actually read from left to right, so although
they've covered the end of the ID- [audience member chuckles] -yeah, there we
are that was the realisation, it's all actually in the hex there. It was
utterly useless. I did message some people saying "just to let you know, you've
y'know, not redacted it at all. I got no responses. I don't think anyone
deleted any posts... I don't understand myself, but... there we are. I would
say a better redaction would be something like this. Obviously we're now
covering the actual part of the data that converts into the information. How
much you want to redact is up to you, it's personal choice, you might decide to
do the whole ID, you might decide to leave the country code, you might decide
to partially redact - that's fine, just make sure you know what it is you're
redacting, instead of... not at all.

So unfortunately I wasn't quite able to discuss how all the data was encoded,
I wasn't able to work it all out myself, and I'm just being told I have five
minutes to wrap it up so I've eicded to leave this as a challenge to the
audience. That's my excuse at least. I have seen, and this is albeit rarely,
there's sometimes a temperature stored at the end of the chip. You might
sometimes see, I might have to- yeah so there's that 'T:' and that's sometimes
the temperature. I haven't been able to work out how that's encoded. I also
haven't been able to find out much information on the 'bits' section at the
end. All the information that I found- all the documentation, all just calls it
"extra information" in quotes with no indication as to how that's useful, what
systems might use that, so that's another challenge. If you do find these out
please get in touch, my Twitter handle is down there in the bottom left. The
prize for that is that I'll think you're very cool. Not really got anything in
terms of monetary prize I'm afraid but, you get what you got. I'm going to wrap
this up and I always suck at doing endings so I'm just going to say thank you
everyone for coming to the talk, I really enjoyed doing this and I appreciated
it, and yeah- thank you [applause] [off-screen voice: thank you]

[off screen voice: questions?]

"Not so much a question as much but challenge accepted" Challenge accepted?
That's brilliant "no, some of the bits at the end are used for vaccinations for
certain things like parvovirus" are they? "yes" okay well you win the prize,
I think you're very cool [laughs] that's really interesting to learn now

"so actually I do have a question which kind of follows on from that, this
isn't a propriatary system that you're using that's one manufacturer that's
making them this is a-" it's open source "so that data that you've spoken
about must be defined somewhere, surely" "it's defined per manufacturer, each
manufacturer can have their own interpretation" I also could have saved myself
a lot of time by just reading the ISO standard for this which does outline how
it all works - at least in theory but that cost like 40 quid from their website
so "so it's probably behind an ISO standard?" probably- uh yeah ISO... I can't
remember the number, 1-8 something.

[off screen voice: anyone else?]

I also want to say none of this is exclusive to the Flipper Zero, I have tried
doing it with a proxmark. I didn't have one at the time hence why I gave this
talk very 'Flippercentric' but I have done it with a Proxmark 3, it actually
gives- it still doesn't tell you... so when I mentioned about how the- all the
websites I gave I should have been seeing more data it actually gives you less
it tells you less of the hex that's on there so... you can do it on other stuff
I'm not saying it's Flippercentric but that's just what I used, and obviously
anything that can read microchips will probably have a feature for this

[Thank you again]

Thank you very much!

[applause]

# Addendum:

Firstly I want to say thank you again for BSides London for giving me the opportunity to give my first talk on their rookie track. They are an incredibly friendly team and I would recommend it to anyone wanting to give their first talk.

Secondly, I have a few things I would like to clear up:

1. The data is stored as Least Significant Bit

2. By "walking the one" what I meant was that I was setting each nibble to '1' and then seeing what changed. What I mentioned, but didn't elaborate on very well, was that this skipped over quite a few bits. A more fruitful method was to set each nibble to 8, then 4, then 2, then 1 - so that only one bit was set at a time and I actually moved across the nibble rather than skipping.

3. The ISO format is 11784/11785.

4. The proxmark 3 actually showed lots of useful information... when I used the right command. `lf fdxb read -@`is for continous read and only shows the hex. `lf fdxb read` gives much more useful information, as the headings were named instead of just 'Bits' 1 through 5.

5. Just as I figured out how the Flipper stores each of the 'Bits', they renamed them to be much more descriptive and align with the Proxmark 3. I will talk about this in my in-depth write-up of FDX-B
