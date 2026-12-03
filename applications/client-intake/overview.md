# Building a Residential Client Intake Tool Around the Design Conversation

Before I start drawing a residential project, I need to understand what the client wants the home to do. A list of rooms is part of that, but it leaves out a lot. How do they cook? Where does everyone come in with shoes, bags, and groceries? Does working from home mean an occasional laptop at the kitchen table or a room where someone can close the door?

Those details become the design program: the needs, activities, priorities, and constraints that guide the drawings. I wanted a better way to collect them, keep them together, and return to them as the project developed.

I developed [Client Intake](https://residential-intake.vercel.app/) for that purpose, working on it intermittently over a few months as the need arose. I directed the development through Codex, bringing the questions and workflow decisions from my construction and drafting work at [Danny and Associates](https://danny.associates/). The application grew through successive revisions to the questionnaire, the interface, and the documents it produces.

That follows the same approach I described in [building Railing Generator one needed feature at a time](https://github.com/syndicatdotai/daniel-powell/blob/main/workflows/PUB-0074-incremental-railing-development.md). I work through a practical need, decide which parts are likely to recur, and turn those parts into something I can use again.

## Let the project determine the questions

The current application focuses on single-family residential work: remodels, additions, and new construction. Each has its own scope questions. A remodel needs to account for what exists, what stays, and whether people will occupy the house during the work. An addition raises questions about its location, its connection to the existing house, and the services it will need. New construction starts with the overall layout, site relationship, foundations, utilities, and room requirements.

Within that scope, the client selects the rooms involved. Selecting a kitchen opens a kitchen program. Selecting a bathroom or home office brings in the questions for those spaces. The room programs cover the details that make a generic room label useful: activities, equipment, fixtures, storage, layout, and the particular changes someone wants.

The wider questionnaire keeps those answers alongside household needs, site conditions, architectural preferences, materials, accessibility, energy goals, budget, and schedule. There is room for written comments because a predefined selection can only carry so much meaning.

I also wanted someone to be able to start with whatever they knew. A client may know exactly what is frustrating about the kitchen and have no settled answer about finishes or budget. All answers are optional. They can record the useful information now and return to the unresolved parts later.

This fits into the larger [intake process I use when starting a project](https://github.com/syndicatdotai/daniel-powell/blob/main/workflows/PUB-0063-project-intake.md): capturing the first conversation, adding observations from a site visit, and developing the record as more information becomes available. The questionnaire gives the residential design portion of that process a consistent structure.

## Changing the scope should preserve the thinking

One of the more important decisions was what should happen when someone changes a selection.

Suppose a client selects a kitchen remodel, answers the kitchen questions, and later removes the kitchen from the scope. Those answers may represent a useful conversation. They may also have unchecked the room accidentally.

The application hides the kitchen page and retains its answers in the project. Selecting the kitchen again brings them back. The same principle applies to information made inactive by other scope changes. The complete JSON export retains that information, while the readable brief follows the active project scope.

Saving also happens as information is entered or a selection changes. It does not depend on reaching the next page. Projects are saved in the browser on the device being used, and JSON provides the portable record for moving a project elsewhere or keeping a separate backup. Browser storage and an exported file are separate copies; exporting captures the current state.

These decisions reflect how early design conversations actually move. Someone considers an option, puts it aside, and sometimes comes back to it. The software needs to preserve that work.

## Review the unanswered questions

Optional answers created another useful requirement: a way to see what still needs attention.

The review page gathers the active unanswered questions into one list. Selecting an item takes the user to that question. A review bar lets them move through the outstanding items, return to the list, ignore an item, or leave review. The list updates as answers are added.

Ignoring a question records a deliberate decision to pass over it. Those flags can be reset separately from the answers, so someone can reconsider the unanswered items without disturbing the rest of the project.

This gives me a practical agenda for a follow-up conversation. I can see which parts of the program are still open and work through them with the client.

## Carry the program into a document

The intake needs to produce something useful beyond the form. I added a PDF export with project identification, section headings, the active answers and notes, page numbers, and an appendix of outstanding and ignored questions. It uses JetBrains Mono to stay consistent with the application.

Markdown and plain text exports make the same active information easier to carry into notes, other documents, or an AI conversation. JSON preserves the editable project, including inactive answers and review flags, so it can be opened again in the application.

Each format has a practical role. The PDF is a readable document to review or share. Markdown and text are convenient working material. JSON retains the structure needed to continue editing the intake.

Earlier versions explored stored client records, AI-generated summaries, and an exterior concept-image workflow. That work helped establish the connection between the questionnaire and a design brief. The current release concentrates on capturing the program, reviewing it, and exporting it, with a separate command-line path for AI-assisted work.

## Refining the interface

Much of the development involved using the application and describing what needed to change. I could be specific about the behavior without first deciding how the code should implement it.

Some revisions were small but affected the experience throughout the form: matching labels and controls to the selected font size, centering checkbox text, reducing excessive space between questions, and choosing the appropriate phone keyboard for numerical or contact fields. On mobile, the previous and next controls stay at the bottom, with enough scroll clearance to bring the last inputs above them.

I wanted the application to share the visual language of [my website](https://danielmpowell.com/) while keeping most of the screen available for the questions. That meant paying attention to spacing and navigation as well as the larger features.

## One questionnaire, two ways to work

The command-line interface gives an assistant access to the same questionnaire and project rules used by the browser application. It can read the schema, create or update a project from structured inputs, list unanswered questions, and generate JSON, PDF, Markdown, and text outputs.

That makes an interview workflow possible. I can provide notes or answer questions conversationally, and an assistant can map confirmed information into the appropriate fields. It can then use the active question list to identify useful follow-ups. Raw source notes remain separate from the confirmed answers used in the report.

The downloadable package includes an interview skill and an [AI workflow guide](https://residential-intake.vercel.app/ai-guide.md). These give the assistant the field definitions and the procedure for working through the program. The browser and command line exchange projects through JSON, so a project can move between a conversation and the visual form.

For example, I could start with a description of a proposed addition, have an assistant organize the confirmed requirements, then open the resulting project in the browser to review the room programs. After changes, I could export the updated project and continue from that version.

## A small application that can travel

The current application uses HTML, CSS, and JavaScript, with the questionnaire defined in JSON. Shared JavaScript handles question relevance, saved project data, and exports. A Node.js build script packages the browser code, and jsPDF produces the reports with an embedded JetBrains Mono font.

The source is maintained in a separate private GitHub repository. Vercel hosts the static application. Project answers are saved on the user's device, and PDF generation happens there too. The hosting supplies the application files; it does not store the client records.

The downloadable edition includes the application code, fonts, PDF library, desktop launch scripts, and setup instructions. With Node.js 22 or later installed, it can run locally without an additional dependency installation or build step. It can also work offline after that setup. The download menu offers the application by itself or a package containing the current project as well.

This was an important part of the design. Someone should be able to keep a usable copy of the tool alongside the information they collected with it.

## Use it and make it your own

[Client Intake is free to use](https://residential-intake.vercel.app/). You can [download the application](https://residential-intake.vercel.app/downloads/residential-intake.zip), modify the questionnaire and code, and use it for your own residential architectural work, including with an AI assistant.

You can also remove my branding and replace it with your own name, business, logo, links, and report branding. The included [use and modification permission](https://residential-intake.vercel.app/usage.txt) covers the application and questionnaire; the bundled fonts and libraries retain their own licenses.

I built it around the information I want available when I begin a residential drawing project. Someone else's practice may need different questions or a different presentation. The downloadable code gives them a starting point they can adapt to that work.

For questions or feedback, [reach me on LinkedIn](https://www.linkedin.com/in/daniel-powell-c-uas-systems).

## Earlier published account

The LinkedIn summary below describes an earlier version with AI summaries and concept visualization.

## LinkedIn Summary

I built software for my architectural clients to work through a detailed design program before getting too far into the drawings.

The intake covers the spaces they want, but it also asks how they actually use their home. Do they cook regularly or mostly prepare quick meals? Do they entertain in the kitchen? Do they work from home and need a private office or a shared workspace? Are there children, pets, hobbies, or outdoor activities that need to be accounted for?

There are questions about things like a workshop, pantry, guest suite, mudroom, or outdoor living area. Clients can select what applies and add their own comments. Other sections cover architectural styles, materials, finishes, site conditions, accessibility, energy goals, budget, and scheduling.

I built in progress tracking and saved responses so the intake can be worked through over time. The answers stay organized under the individual client.

From there, the AI summary workflow brings the completed answers and any additional notes I select into a written design brief. I can generate a short overview or a more detailed version while still referring back to the original responses.

The application also includes a visualization workflow that develops an image prompt from the summary. I can edit that prompt, choose a visual style, and generate an exterior concept image to discuss with the client alongside the written program.
