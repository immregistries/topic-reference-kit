# The Small Group Topic Reference Type

A Small Group Topic Reference is the document of one Small Group: a work group
whose members commit to meet, and to be present, for one cycle of work. It
holds the group's plan before it starts, its working record while it meets,
and its closing record after it ends. It is the Standing Topic Reference of
the group's own topic, which is separate from the topics the group's work is
about.

It may be public or private. Most are private and readable only by the group:
its members, its reviewers, the people running the larger effort, and the
topic's own team. When InteropHub hosts it, InteropHub decides who may read
it; the type does not. A group working in the open may publish its guide like
any public Topic Reference.

It is usually 10 to 25 pages. It grows by one short Meeting Record entry per
meeting.

## How it differs from a general Topic Reference

| | General Topic Reference | Small Group Topic Reference |
|---|---|---|
| Written for | A community working on a topic | The members and reviewers of one work group |
| Lasts | As long as the topic is worked on | One cycle, then kept unchanged as the record |
| Holds | The topic's definitions, decisions, and open questions | The group's plan, meetings, and outcome. The deliverables themselves live in the lasting topics' Topic References |
| Visibility | Public or private | Public or private; usually readable only by the group |

The group's deliverables belong in the Topic References of the lasting topics
they are about, not here. This document says what was planned, what was done
and decided, and where the results went. Link those topics in Related Work.

## What it holds

| Part | Contents |
|---|---|
| Front section | Executive Summary (the group's purpose and current state, for a reader who reads nothing else) and Scope, as in every Topic Reference |
| Primary infographic | The group's plan at a glance: the cycle, its meetings, and what it will produce |
| Related Work | The larger effort's topic and the lasting topics the group works on |
| SG-1 to SG-8 | The sections below |
| SG-9 | Appendix: Resources |
| Working decisions | Decisions about the document itself, and the group's open questions |

The **Scope** in the front section is the group's scope: what is in and out
of it, and the question the group is answering. Write it before recruiting and
refine it after the kickoff review round.

The sections, by the ID each one's heading carries:

| Code | ID | Default title | Holds | Written |
|---|---|---|---|---|
| SG-1 | `about-this-group` | About This Work Group | Why the group exists, the larger effort it belongs to, the cycle dates and working day, and the commitment asked of Group members | Before recruiting |
| SG-2 | `planned-deliverables` | Planned Deliverables | What the group intends to produce and where each will live | Before recruiting |
| SG-3 | `how-the-work-is-divided` | How the Work Is Divided | Teams or sub-groups, who leads each, and what each owns | After the kickoff round |
| SG-4 | `participants-and-roles` | Participants and Roles | The Group and Reviewer participants, with organizations and roles | Throughout |
| SG-5 | `starting-information` | Starting Information and Questions | What the group already knows, the questions it starts with, and the answers as they come in | Kickoff, then throughout |
| SG-6 | `meeting-record` | Meeting Record | One entry per meeting: decisions, assignments, and a link to the meeting's notes | After each meeting |
| SG-7 | `actual-deliverables` | Actual Deliverables | What was produced, with links, and what changed from the plan | At closeout |
| SG-8 | `closeout-and-handoff` | Closeout and Handoff | What happens next, who owns it, open issues, and lessons for the next cycle | At closeout |
| SG-9 | `resources` | Appendix: Resources | The project plan, prior work, specifications, test tools, and the lasting topics | Throughout |

The ID is fixed; the title is a default. Retitle a section to suit the group,
but keep its heading ID, such as `# Who Is Doing What {#how-the-work-is-divided}`,
so the type's checks and links to it keep working.

Every section is created at the start, including those written at closeout.
Until a section is written, say so in one line, such as "Written after the
kickoff review round." or "Written when the group closes."

## Rules

- **Write the plan before recruiting.** The front section, SG-1, SG-2, and
  SG-9 are ready before anyone is invited, so people can read the plan before
  they commit, and the kickoff review round has something to review.
- **Say what is asked of Group members.** SG-1 states the meetings, the
  working day, and the commitment: Group members attend the meetings; people
  who cannot attend most of them take part as Reviewers.
- **Name people, not their contact details.** SG-4 lists names,
  organizations, and roles, copied from the group's roster. It never lists
  email addresses or phone numbers. A person who leaves is marked as having
  left, not removed from the record of what they did.
- **Keep meeting entries short.** A Meeting Record entry holds the date, the
  decisions, the assignments, and a link to the meeting's notes. The notes
  themselves stay with the meeting; the guide does not copy them.
- **Put deliverables where they last.** A deliverable is written in the Topic
  Reference of the lasting topic it is about. SG-7 links to it.
- **Freeze it at closeout.** When the group closes, write SG-7 and SG-8,
  release a final version, and mark it as the closed record. After that the
  document is not changed; a later cycle starts its own.

## Lifecycle

| Group status | The document |
|---|---|
| Planning | Draft written by the organizer, reviewed privately if wanted |
| Recruiting | Version 0.1 released, so people can read the plan as soon as they join. The kickoff review round opens on this version |
| Active | SG-3, SG-4, SG-5, and SG-6 updated after the kickoff round and after each meeting |
| Handoff | SG-7 and SG-8 written. A final review round may include the reviewers |
| Closed | A final version released as the closed record. No further rounds |

## The kickoff review round

The group's first homework is a review round on the plan, open to Group
members and Reviewers, on the version released for recruiting. It keeps open
into the first weeks of the cycle, so people who join late can do it. Its
answers shape SG-3 and SG-5 and refine the Scope.

Copy these review questions into the round, and change them to fit the group.
Each is under 300 characters, as InteropHub requires.

| # | Question | Asks about |
|---|---|---|
| K-1 | Which part of the work do you want to take on, or help with? | SG-3 |
| K-2 | Which systems, products, or data will you bring to the work? | SG-3 |
| K-3 | What should be in scope that isn't, or out of scope that is? | Scope |
| K-4 | What do you already know, or have already done, that the group should start from? | SG-5 |
| K-5 | Which of the planned deliverables matters most to you, and why? | SG-2 |
| K-6 | What could keep you from taking part as planned? | SG-1 |

Attach K-3 to the Scope and the others to the section they ask about, so the
answers sit beside the text they are about.

## Creating one

```powershell
python process/tools/new_topic_reference.py "<folder>/<group-id>" `
    --visibility private --kept-in workspace --hosting interophub `
    --hub <InteropHub address> `
    --reference-type small-group `
    --title "<Group name>" --topic <number> --topic-name "<Group topic>" `
    --location "<where the folder is kept>"
```

Use `--visibility public` for a group working in the open. This creates the
front section, Related Work, SG-1 to SG-8, SG-9, and the working decisions
appendix. It records `"referenceType": "small-group"` and the type's version in
`guide.json`.

## Changes to this type

The type's version is in `type.json`. When it changes, the change and how to
bring a document up to it are recorded in the templates' `CHANGELOG.md`.

- **Version 1** (templates v0.31.0): sections SG-1 to SG-9 and the kickoff
  review questions K-1 to K-6.
