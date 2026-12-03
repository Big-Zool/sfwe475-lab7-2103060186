# Week 7 Task Board

## 3. Smoke test

| # | Check | Before | After fixes |
|---|-------|--------|-------------|
| 1 | Open /tasks, no red errors | Fail | Pass |
| 2 | Add Buy milk, it appears straight away | Fail | Pass |
| 3 | Press F5, Buy milk is still there | Fail | Pass |
| 4 | Empty title shows a message | Fail | Pass |
| 5 | Click a task, detail page opens | Fail | Pass |
| 6 | Keyboard only: add a task, focus is visible | Fail | Pass |

## 6.2 Test plan

| Bug | Exact action to run | Expected result |
|-----|---------------------|-----------------|
| Missing 'use client' | Open /tasks | List shows, no red errors |
| Form not sent to server | Add Buy milk, then press F5 | Buy milk is still there |
| Title had no name | Add Buy milk | Task is saved with its title |
| Empty note rejected | Add a task with no note | Task is added |
| Page not rebuilt | Add a task, do not refresh | Task shows right away |
| Form not cleared | Add a task | Fields are empty after |
| Errors not shown | Add with an empty title | "Title is required" shows |
| URL id is a string | Click a task title | Detail page opens |

## 7. Bug notes

| Symptom | Boundary | Cause | Fix | Commit message |
|---------|----------|-------|-----|----------------|
| Red error box on /tasks | Server to client | TaskCard uses useState but had no 'use client' | Added 'use client' | Mark TaskCard as a client component because it uses useState |
| Task gone after F5, no request in Network | Browser to server | The form kept the task in the browser and never called the server action | Connected the form to createTask with useFormState | Send the new task form to the createTask server action instead of local state |
| Server got no title | Input to schema | The title input had no name, so the form did not send it | Added name="title" | Add name attribute to the title input so the form sends it |
| Task not saved, "Note cannot be empty" | Input to schema | An empty input arrives as '' and .optional() only allows undefined | Turn an empty note into undefined in the schema | Treat a blank note as undefined so the optional note passes the schema |
| Task saved but list not updated | Store to screen | Nothing told the page to rebuild after saving | Added revalidatePath('/tasks') | Revalidate /tasks after adding a task so the list shows it right away |
| Title stays in the box after adding | Store to screen | The form did nothing when the save succeeded | Reset the form when state.ok is true | Reset form after a successful add |
| Empty title shows no message | Server to client | The server sent the error but the form never showed it | Show the error under each field | Show server validation errors under each field and link them with aria-describedby |
| Clicking a task shows 404 | Input to schema | The URL id is the string "1" but the store looks for the number 1 | Number(params.id) | Convert the URL id to a number before looking up the task |
