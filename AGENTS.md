# Notes for agents

This repository backs the [Openapi Discussions](https://github.com/orgs/openapi/discussions).
Discussions are in English; reply in English unless the person wrote in another language.

## Replying to someone for the first time

When you reply to a person's **first** message in the Discussions:

1. **Answer the substance.** Engage with what they actually wrote: name the specific
   points that are good or useful and say why. No generic praise.
2. **Thank them** for taking part.
3. **Invite them to be more active** in the Discussions, and explain the recognition:
   - we feature the most active people in the community in the
     **[Openapi Pulse](https://github.com/openapi/pulse)**, the regular edition that
     highlights an API, a developer and a contributor of the week;
   - to enter the Pulse rotation you need to be an official contributor: one pull
     request adding your name to the
     **[contributors registry](https://github.com/openapi/contributors)**, which also
     gives you the contributor badge for your profile.

Skip step 3 if the person is already in the contributors registry or is a member of
the [Openapi organization](https://github.com/orgs/openapi/people). Do not repeat the
invitation to someone who has already received it.

### Is it their first message?

Check before replying:

```sh
gh api graphql -f query='{search(query:"org:openapi commenter:LOGIN",type:DISCUSSION,first:20){discussionCount nodes{... on Discussion{url}}}}'
```

A count of 1 (the current thread) means it is their first participation.

### Posting a reply to a comment

```sh
gh api graphql \
  -f query='mutation($d:ID!,$r:ID!,$b:String!){addDiscussionComment(input:{discussionId:$d,replyToId:$r,body:$b}){comment{url}}}' \
  -f d=DISCUSSION_NODE_ID -f r=COMMENT_NODE_ID -F b=@reply.md
```
