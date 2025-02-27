1.          TryHackMe's Attacking Active Directory Path:   
      •          This path provided a comprehensive understanding of AD exploitation  techniques. It was a game-changer in terms of understanding how AD  environments work and how to exploit them effectively.   
  
      
•          PEH Course from The Cyber Mentor:   
      •          The Practical Ethical Hacking (PEH) course by Heath Adams (The Cyber  Mentor) was instrumental. It covered a wide range of topics from the  basics to advanced penetration testing techniques.   
  
      
•          T3birus Linux and Windows Privilege Escalation Courses:   
      •          These courses were crucial in mastering privesc techniques. They  provided in-depth knowledge and practical skills for both Linux and  Windows environments.   
  
      
•          Over 120 Boxes:   
      •          I tackled over 120 boxes from various platforms. This was intense  and at times overwhelming, but it built my confidence and honed my  skills.   
  
      
•          Hats Off to IppSec:   
      •          Special shoutout to IppSec, whose videos saved me tons of time while  solving the boxes. His walkthroughs were invaluable in learning  different techniques and approaches.   
  
      
    Another person 
    
         Why OSCP:   
     TL;DR: vanity.   
     Every year or so,  I feel an itch to get a new cert that's harder  than the previous one. The progression went from CompTIA certs to SANS  certs in forensics and malware reverse engineering which landed me in  pretty demanding jobs. Recently, I took a step back to take a less  demanding job, but with that, came a compulsive itch to tickle my brain  with something demanding. I'd heard of OSCP, and the horrors. Purely out  of vanity, I figured there's no better way to feel good about myself  than to get this cert. I had no incentive to  get a new job, or to get  promoted or to make more money or anything like that because I am  already in highly overpaid role.   
     How I did it:   
     TLDR: 4 months of prep. 1.5 month for PEN200, then 2.5 months of labs.   
     At the end of December, I signed up for LearnOne. The discount  didn't matter to me because my employer paid for it, but it definitely  helped. Starting in January, I skimmed over the PEN-100 modules to  familiarize myself with Kali Linux, and then started PEN-200 full speed.  With a wife, toddler and a newborn, it wasn't easy to make time to  study at home, but I went through the modules as often as I could at  work. I completed the course in about a month and a half. It was like  drinking from a firehose. Never had I ever felt so overwhelmed by so  much new and exciting knowledge at such a pace. Really enjoyed the  learning process.   
     After PEN200, I dove right into the challenge labs. I was very  quickly humbled by Medtech when I spent an entire week trying to figure  out how to get an initial foothold. That's when I had to take a step  back, go through Portswigger, and then try again. Overall, Medtech took  me at least 2 weeks. Followed by another week for Relia. Did a couple PG  practice boxes, and then dove straight into OSCP A B and C so could get  the 10 bonus points. I think the practice tests were easier because  they were smaller AD sets, but some of the standalones were absolutely  brutal. Before I moved on to more PG boxes, I took a few weeks off from  studying as I realized that I was spending way too little time with  family, and way too much time at the desk.   
     My next prep work as PG boxes. I think I did about 25 PG boxes  total, mostly windows. I didn't watch any Ippsec walkthroughs, but I did  follow TJ Null's list for PG boxes.   
     I also read the HTB Academy's Active Directory course, which I think  is absolutely excellent. I didn't complete it, but I studied and took  notes on the portions that I found relevant. I basically entirely  replaced my PEN200 AD notes with the HTB Academy's AD notes because HTB  material was so much better.   
     Walkthroughs: I really really enjoyed S1REN!'s PG practice boxes walkthroughs. Highly recommend.   
     I have no opinions about Ippsec because I didn't watch his videos  because I wanted to focus as much as possible on Offsec material, and I  considered HTB boxes as more of a "distraction" of sorts from the Offsec  way of doing things. Don't trust my opinion blindly though, since there  are so many people out there who love IppSec for good reasons. If  you're tight on time, I'd skip Ippsec. HOWEVER, I highly recommend you  to bookmark his website [ippsec.rocks](https://ippsec.rocks/) where you can keyword-search for walkthrough. This is incredibly helpful and I am very grateful to Ippsec for doing this.   
     Tib3rius: Cough up the $30 or so and purchase the Windows/Linux  privesc bundle by Tib3rius. It's not better than PEN200's material by a  whole lot, but it's still better.   
     My exam experience:   
         I knew this would not be easy, but it was much harder than I  imagined. This was because against by best judgement, [1] I started  later in the day, and [2] I didn't take as many breaks as I should have  and [3] I forgot it KISS - Keep It Simple Stupid. Up until the 12 hours,  I had 0 points. I finally made progress only after I backed off from  the complex approaches and tried something ridiculously simple. After  initial foothold,  it was super easy. Same with my next standalone.  After initial foothold, it was super easy. Couldn't crack into the other  2 standalones because I was just too exhausted from beating my head  against the keyboard for 12 hrs. Had I taken a step back and got some  rest, perhaps I would've been in a better mental state to tackle all the  boxes.   
     Tips for preparing:   
      •          Get the 10 bonus points. I wouldn't have passed if I hadn't.   
  
•          For SQLi, do Portswigger modules first before doing the PEN200  modules. Portswigger has interactive exercises that solidify your SQLi  knowledge before you can put it into practice. Don't bother with the  Blind SQLi portions (except for what you need to do to get your 80%  completion)   
  
•          Don't waste time by being stuck. Don't tRy hARdER when all you're  doing is beating your head against the keyboard and burning yourself  out. Look for solutions. The goal is to learn, and the time you spend  pulling your hair out is better spent on adding more knowledge to your  arsenal.   
  
•          Do the PG boxes, but again lean on walkthroughs as needed. Out of  the 20+ boxes I did, I think I pwned only 2-3 boxes on my own.   
  
•          If you are not on a time crunch, give yourself the time to learn  from HTB Academy, TCM, etc before jumping into PEN200. If I had known  any better, that's what i would've done. If you are like me and are  willing to take on a challenge at the cost of family life and Work life  balance, go ahead and throw yourself into the fire. Otherwise, I'd  recommend taking a softer  and longer ramp up approach.   
  
•          Take notes but don't bother wasting time on learning how to write  reports. As long as you take screenshots, you'll be able to slap  together a report on exam day. Way too many people overcomplicate report  writing. Use the OffSec template. It's ugly, but 70 points is 70  points.   
  
         Tips for exam:   
      •          Keep it simple. If you find yourself pulling your hair out trying to  figure out how to exploit a machine, you're likely going down the wrong  path. The vectors of exploit are very simple, but only slightly out of  reach. Perhaps you under-enumerated. Or maybe you went straight to  trying complex solutions without trying the easy solutions that were  right under your nose the whole time.   
  
•          Start early even if you're not a morning person. I started at midday, which was a mistake.   
  
•          If you get stuck for too long, go for a drive or just step away.   
  
•          Do everything twice. On the first go, just do the hacking and don't  worry about the notes too much. After you've got enough points, revert  the machines, then go back through your steps, taking VERY thorough  notes and screenshots.   
  
         Good luck, all!