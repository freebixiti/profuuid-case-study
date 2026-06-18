# Selected Code Excerpts

These excerpts are simplified and sanitized. They are meant to show engineering/product approach, not expose the production codebase.

## Structured AI Workflow Boundary

```ts
type AiWorkflowResult<T> = {
  ok: true;
  data: T;
} | {
  ok: false;
  error: string;
};

async function runAuthenticatedWorkflow<TInput, TOutput>(
  workflowName: string,
  input: TInput
): Promise<AiWorkflowResult<TOutput>> {
  const session = await getCurrentSession();
  if (!session) {
    return { ok: false, error: "User is not authenticated" };
  }

  const response = await fetch(`/functions/v1/${workflowName}`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Authorization: `Bearer ${session.accessToken}`,
    },
    body: JSON.stringify(input),
  });

  if (!response.ok) {
    return { ok: false, error: "Workflow failed" };
  }

  return { ok: true, data: await response.json() as TOutput };
}
```

## Example Product Contract

```ts
type VacancyFitInput = {
  vacancyUrl: string;
  userProfileId: string;
};

type VacancyFitOutput = {
  fitScore: number;
  strengths: string[];
  gaps: string[];
  interviewPreparation: string[];
  recommendation: "apply" | "consider" | "skip";
};
```

## Product Rule

AI-generated output should become reviewable product state:

```ts
type ReviewableAiSection = {
  generatedAt: string;
  source: "resume" | "assessment" | "vacancy" | "interview";
  status: "draft" | "reviewed" | "edited" | "shared";
  content: unknown;
};
```
