+++
date = '2026-12-01T09:23:58-04:00'
draft = false
title = 'Passing The OSCP'
+++
# Success At Last
My first post on this blog was about how I failed the OSCP, and how dissapointed I was by it. I wanted to do more blog posts in the meantime but I was focused on preparing for a second attempt, and after a very difficult second exam I am exhilerated to say I passed. I want to use this post to talk through the gap between my last attempt and this one and how I ended up passing.

# The Mental Reset
That first exam attempt took a lot out of me. I had purchased the exam exactly a year prior to my first attempt, and through that time I had moved homes, had a child, and went through some other unexpected life changes. Throughout everything I practiced, labs almost daily and the thought of this certification constantly in the back of my mind. That all lead me into the first attempt that I did back in June, which did not go my way as I had 60 points and needed a minimum of 70 to pass my exam.

I could have theoretically taken another attempt a month later but at that point I had enough, it was so much focus for so long I could not keep going. So I took a break, spend time with the family, we did a lot of traveling and just relaxing. I had also changed my PC from Windows to Linux, Fedora to be specific. I might make a post sometime about this transition but one thing I did not take into account was that my new setup of Fedora and Wayland would not be allowed for the exam. Regardless, after a long break I finally decided it was time to get back into it.

# Round 2 of Prep
I honestly did not spend a ton of time doing labs this round, exam was on November 16 and I started focusing on labs early in October. I had less need of lab practice this time as I felt strongly I already had all the skills needed to pass. My previous attempt ended at 60 points which was just shy of passing, and while I never learned the solution I did not think the issue was lack of knowledge I just was not making good decision making. The ability to do the right scans and understand how to use that data was what I focused on growing this time around.

I also made a point to focus on standalone machines, that is where I failed the first time. When I first started preparing for the OSCP Active Directory terrified me, I had never done anything like that before so I went all in learning everything I could and doing tons of labs. As a result of this, the Active Directory set ended up being the easiest portion of my first exam. I did do some more Active Directory labs at the beginning of this second round of prep to make sure the muscle memory was still there, but beyong that I mostly focused on standalone machines.

Another big concept to focus on was my troubleshooting mentality, which I gave less attention to the first round. This mentality describes the thinking process when I feel like I have exhausted all options on all labs, what do I do? it defintely was not more scanning, highly unlikely some special wordlist would uncover an endpoint that standard wordlists dont have. I also should not focus on trying the same exploit over and over if it did not work the first time, likely means the machine is patched. There were a lot more concepts like this that I had written down what to do, and what NOT to do.

After this new focus on standalone machines and troubleshooting was done, all that was left was to take the exam.

# Calm Before The Storm
I decided to take it easy in the days leading up to my exam, I made sure not to do any labs 5 days prior to the exam date. Instead I tried to just relax, have some peace and spend time with family. I would review notes daily of course, and add more but no more than 1-1.5 hours of effort per day.

I truly believe the final days before an exam should be the most peaceful, it allows your mind to perform at its peak come the day of examination. On that final night I made sure to sleep early, as I had an early start the next day.

# Game Time
I woke up at 5:30 AM and started preparing my PC and setting up the proctor software so I could start at 6 on the dot. I do not normally wake up this early but this was intentional, last attempt I started at 11 AM, I am not a night person so as it got late I got tired and ended up sleeping an entire 7 hours during the exam window and waking up early for 4 more hours of testing before calling it. This time I was not going to do that, I was going to try 18-19 hours straight testing, and if I dont have enough points call it early. I dont do well on minimal sleep so this was my best option

## Strong Start
I had a very strong start, after initial scans on everything I went straight into Active Directory set. The classic test advice is do the hard stuff first and easy stuff last, and Active Directory was easy but I really wanted to get it out of the way and dedicate all my focus to the standalones. The set is also 40 points total so I thought it would be good to just get those points on the board.

This set was definitely harder than my first set, it required a lot more reconnaissance and reading through a bunch of files which took a lot of time. I still managed to have the whole set done and dusted by 10:30 AM, merely 4.5 hours after starting. this was 40/100 so only 30 more needed to pass.

I finished the AD set fast like this the first time though, and then did not get anything till the next morning(15 hours later) so I did not let this get me overconfident. I told myself that at least now I could focus on the hard part for the rest of the day.

## The Grind Begins
I actually had a decent start to the standalones as well, 3 machines and this time I got two Windows and one Linux. I am better at Linux, and the Linux box looked like it had less red herrings so I went straight into that and pushed through and thankfully it was fairly easy. Still took a couple of hours going through the motions of gathering data, analyzing and trying various things but I got it solved really quick. Initial access and privilege escalation came very smooth, I dont think I got stuck for even a moment and by 12:30 PM I had both flags down putting me at 60/100 points to pass. That was the score I ended on last time but this time I was only 6.5 hours into the exam so my pace was WAY better. I took a break to eat lunch and relax as it had been a grind through the morning and got back into it around 2 PM.

This is where the trouble came, the Windows machines were not as easy as the Linux one. I went back and forth between the two, if I got stuck on one I would move on and come back to it after getting stuck on the other. I was still gathering information though, rarely did I get totally stuck I just could not understand how to use the new information I was getting. This went on till about 5 or 6 where fatigue really started to set in. I decided to try taking a nap, that way I could get refreshed and maybe work later into the night. I was not able to actually sleep but the mental break was nice. I got back into it around 7.

Here is where I tried using some of that troubleshooting methodology, I decided that I would only focus on a single machine first and give it my absolute full effort. I only needed 1/4 remaining flags so it made sense to me, I picked the box I thought was easier. Then I set a rule for myself, try not to exploit but learn everything you can about the box. Do NOT stop unless you cannot learn anything new. Following this process I focused down one box and really tried to do everything possible with the limited access I had.

## Breakthrough
It was getting late, around 10 PM and still no flag. I was starting to get a little stressed because I dont think I could push much later, maybe 1 AM but I was nearing my limit. At the same time I felt like I was onto something, the previous 1.5 hours of effort told me that an exploit I thought failed should've worked, and I realized I must have made a mistake. I went back and read through some documentation and realized that, sure enough, I had figured out the right exploit hours ago but made a syntax error. I tried the same exploitand got a user shell, giving me 70/100 points in flags, enough to pass.

I did not want to stop at exactly passing so I did try and push a little to see if I could get privilege escalation, I spent maybe 45 minutes on that. I was making progress but was absoluetely exhausted, and I needed additional documentation for my report. I decided to stop there, went back through all my previous completed challenges and took additional screenshots for evidence where it was needed. I eventually stopped and told the proctor I was done around 12:30 AM, about 18.5 hours after starting. I want to say the sleep was blissful that night but I actually stuggled a lot with sleep, maybe I was too worried about writing the report the next day. Yet I felt good, knowing I had enough points to finally pass.

## Reporting Time
Woke up the next morning and had a slow start, but then got to report writing. I got distracted immediately though, I was going to use LibreOffice but did not like code highlighting, so I looked into markdown to PDF generation and had a whole thing with picture formatting not working. I should have figured all this out prior to the exam but I did not realize how much I disliked the LibreOffice format. I eventually figure it out though, I created a markdown report, converted it to ODT, made a few changes in LibreOffice then converted it to PDF.

With the formatting out of the way I got to the report itself, all my reading online said that if you have enough points you just need a competent report to pass so I was not planning on going into crazy detail. I did end up spending a lot more effort than I thought I would, I did not want to leave anything up to chance so I went into as much detail as was reasonable trying to describe the exact test steps. I was out of the house for a good chunk of the writing because I was quite tired of being cooped up after a crazy test day. I did a little bit of writing at a coffee shop, then again at a library. I finally finished it near the very end of the day which meant almost two full waking days were spent purely on test taking. I was so glad it was over

# Reflection
It took slightly over 24 hours, but the following night after I submitted my report I received an email saying I had passed my exam. The pride and feeling of success was great, it had been a long time since I had passed a test like this and the feeling was amazing.

Looking back, I do believe failing once was helpful. I got the experience of taking the exam, and understanding that my weak areas were not technical but due to planning and stress management. I was able to make the necessary changes to remediate that in my next attempt and it paid off in a great way. This is one of those experiences I will remember for a very long time.
