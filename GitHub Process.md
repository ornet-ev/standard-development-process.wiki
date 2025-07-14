## Developing standards with Git and GitHub

This section requires foundational knowledge of Git and GitHub. If you do not
know how Git and GitHub work, you can find educational resources at the
following links:

- [Git and GitHub in a Nutshell: Definitive tutorial for beginners](https://www.educative.io/blog/git-github-tutorial-beginners)
- [GitHub Docs](https://docs.github.com/en)
- [Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf)

Code editors such as IntelliSense products or VS Code integrate well with Git
and support you in staging, committing, pushing and pulling.

### Authoring process

A good practice for authoring is laid out in the following process. It is not necessary to worry - the process is leaner than it looks at first glance:

```mermaid
---
config:
theme: redox
---
stateDiagram-v2
    CreateIssue: Create issue (1)
    Prepare: Prepare (2)
    Publish: Publish (6)
    Review: Review (12)
    Merge: Merge Pull Request (18)
    Close: Close issue (19)
    
    [*] --> CreateIssue: Issue non-existent
    CreateIssue --> Prepare
    [*] --> Prepare: Issue exists
    state Prepare {
        AssignIssue: Assign issue (3)
        CreateBranch: Create branch (4)
        Commit: Commit (5)
        Edit

        [*] --> AssignIssue
        AssignIssue --> CreateBranch
        CreateBranch --> Commit
        Commit --> Edit: Not ready for publication
        Edit --> Commit
        Commit --> [*]: Ready for publication
    }

    Prepare --> Publish

    state Publish {
        CreatePullRequest: Create Pull Request (7)
        PushLatest: Push latest local commits (9)
        DraftPr: Set Draft (10)
        Commit2: Commit & Push (11)
        AddReviewers: Add reviewers (8)
        Edit2: Edit
        
        [*] --> CreatePullRequest
        
        state fork_state <<fork>>
        CreatePullRequest --> fork_state
        fork_state --> PushLatest
        PushLatest --> DraftPr: Not ready for review
        Commit2 --> Edit2: Not ready for review
        DraftPr --> Commit2
        Edit2 --> Commit2
        fork_state --> AddReviewers

        state join_state <<join>>
        AddReviewers --> join_state
        Commit2 --> join_state: Ready for review
        PushLatest --> join_state: Ready for review
        join_state --> [*]
    }

    Publish --> Review

    state Review {
        WaitForReview: Wait for review result (13)
        Comment: Comment received (15)
        Approve: Approval received (14)
        RequestChanges: Changes requested (16)
        Resolve: Resolve (17)
        
        [*] --> WaitForReview
        WaitForReview --> Approve
        WaitForReview --> Comment
        WaitForReview --> RequestChanges
        Approve --> [*]
        Comment --> Resolve
        RequestChanges --> Resolve
        Resolve --> WaitForReview
    }
    
    Review --> Merge
    Merge --> Close
    Close --> [*]
```

