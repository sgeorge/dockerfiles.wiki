The Question always arises *why is there a need for Copyright and Licencing if the content is actually free?*

This is actually done for the user's benefit.

OpenBSD developer [Ingo Schwarze](https://www.bsdcan.org/2014/schedule/speakers/146.en.html) puts it in nice words. You can see the [whole discussion](http://marc.info/?t=150181634500001&r=1&w=2). Relevant parts are given below for the impatient.

---

The definitive and objective answer to the question, quoting from what I wrote on

  http://www.openbsd.org/policy.html

  The above observations regarding moral rights imply that putting
  code under an ISC or two-clause BSD license essentially makes the
  code as free as it can possibly get. Modifying the wording of
  these licenses can only result in one of the three following
  effects:

    1. making the code less free by adding additional restrictions
       regarding its use, copying, modification or distribution;
    2. or effectively not changing anything by merely changing the
       wording, but not changing anything substantial regarding the
       legal content;
    3. or making the license illegal by attempting to deprive the
       authors of rights they cannot legally give away.

Some examples:

 * The GPL is an example of case 1 (not free).

 * Allowing anybody to relicence is an example of case 2
   when added as an additional right to an ISC license.
   At first, it might seem that grants an additional right.
   But that right is utterly useless: The license is already
   as free as it can be, so relicensing cannot grant additional
   rights, and relicensing under more restrictive terms is
   pointless because the code is already available under ISC
   and will remain so.
   Note that relicensing permission is *only* irrelevant for ISC
   and Berkeley 2-clause.  If code is under a not fully free license
   (like GPL or Apache 2.0 or CDDL), then granting the right to
   relicense suddenly makes the code fully free, because anybody
   can then go ahead and (legally and morally legitimately)
   re-release under ISC.

 * "Do whatever you like with this code" is an example of case 3.
   It is misleading in so far as the author *still* retains some
   rights under international law, specifically the Berne Convention,
   and there are things you are *still* prohibited from doing with
   the code, and it is not a good idea to mislead the unwary.
   Besides, it is dangerous because nobody knows whether some judge
   in some obscure jurisdiction might rule that "whatever you like"
   is not specific enough to include "distribute changed versions
   for profit as part of your private business" (or not specific
   enough for whatever might be considered to require *explicit*
   permission in that jurisdiction).  Or some judge might even rule
   that is outright invalid in the first place because of the obvious
   violation of the Berne Convention and consequently grants no
   rights whatsoever.  Using non-standard or fuzzy wording may
   potentially open you up to surprises in some jurisdictions.

**In a code repository should the licence wording be on every file?**

Best practice is:

 1. To have at least one line containing "Copyright (c) ..."
    at the top of each file containing copyrightable content.

 2. Each author (natural person, NOT legal entity like corporations
    or foundations) who made copyrightable contributions to the
    file of which at least parts are still contained in the
    file must be mentioned on such a line.
    If an author did transfer their economic rights (which doesn't
    really make much sense for ISC or BSD 2-clause licensed code,
    but nonetheless, it is occasionally done), you can list the
    legal entity that acquired the economic rights, but then it
    becomes important to add a line, below the Copyright notice,
    reading, for example:
      Parts of this file were written by (name of natural person)
      for (name of legal entity).
    The reason is that the actual authors retain some inalienable
    rights, even when working for hire or contract, and the right
    to be know of as the author is one of these rights that can
    neither be sold nor be given away.

 3. Each Copyright line must contain one year number, separated
    with commas, for each year in which that author made copyrightable
    additions to the file that are still present in the file.  Ranges
    of years separated with dashes are only acceptable if that
    author also made such contributions in each of the years between
    the endpoints of the range.  Usually, only use ranges on lines
    that would otherwise become too long.

Look at /usr/src/usr.bin/mandoc/mdoc_term.c for an example
demonstrating all these rules.

The full text of the license should follow this Copyright notice
in each file.


That said, from a legal standpoint, it is sufficient to have one
license for each Work, so having one Copyright notice for the whole
Work (e.g., program or package) is legally sufficient, too.  But
that is not a particularly good idea for several reasons:

 1. It is less clear and can cause doubt as to which files are
    covered by the central Copyright notice and license.

 2. It is very hard to maintain correctly.  Care is already needed
    when maintaining the notices in individual files, and maintaining
    a central notice correctly is even harder because it is no
    longer even clear in which files to look for the contributions
    of the various authors.

 3. In practice, you will probably sooner or later include files
    from third parties that are available under free licenses.  In
    that case, leaving the Copyright notices and licenses in place
    in those included files is usually required by the third party
    licenses, and those licenses often differs slightly from the
    one you are using for your own Work.  So you end up with some
    files with Copyright notices and licenses and some without,
    which exacerbates the problem explained in item 1.

 4. People maintaining other software will occasionally pick files
    from your software and copy them to their own package.  If you
    failed to add a Copyright notice and license to a file that
    gets picked in this way, there is a higher risk that the person
    taking the file forgets to copy your Copyright notice and license
    into the file before redistributing it.  And worse, how is that
    person even supposed to figure out who, and during which years,
    contributed to that particular file?  Basically, that poor soul
    will be forced to analyze the complete VCS commit history for
    the file and reconstruct the Copyright notice from scratch.

**Or just in a file named "Licence" in the root folder?**

Best practice is to do that *in addition*, because with many files,
it can be hard to figure out the full list of Copyright holders and
applicable licenses, and also because you almost certainly want to
state *somewhere* which the preferred license is for new contributions
to the project.

For an example of such an additional central file demonstrating
many useful features of such a central file, refer to

  http://mandoc.bsd.lv/LICENSE

Oh, and very important:  Never add any Copyright or license goo to
the displayed text of any manual page or the stdout or stderr output
of any program.  Copyright notices and licenses belong into the
source code (of programs and documentation), *NEVER UNDER ANY
CIRCUMSTANCES* into any text displayed to the user.  I regard
displaying Copyright notices or licenses to the user as exceedingly
impolite, because you are basically slapping the user into the face
with this sneer: i value your time so little that i encumber the
output i show to you with irrelevant text, with text that i know
for sure you will *not* need each and every time you run the program
or open the documentation.

Yours,
  Ingo




