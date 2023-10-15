# Summary

[SoftwareMill's diffx][github-softwaremill-diffx] presents a solution to a common problem with testing that will save you _hours_ trying to understand output when code breaks.

Writing tests can often be a challenge. Reading error messages when their assertions fail should never be. No matter what languages or tools you choose, any test presenting you with a wall of text wherein a subtle difference lies between the actual and expected result is a time thief. Until you know that, you can't even begin finding the bug (let alone start fixing it).

Rather than explain with a thousand words, I'll let a pair of screenshots do the talking.

![hard-to-read assertion error][illustration-hard-to-read]

More recent versions of ScalaTest try to help, but it could be more obvious where the actual value differs from the expected.

![easy-to-read assertion error][illustration-easy-to-read]

But diffx makes that difference blindingly obvious.

Hopefully, that's all it took to sell you on this valuable utility. It's redundant to document how to use diffx here—[the official documentation][read-the-docs-diffx] is outstanding—but I present an example to get you started and suggest a few caveats.

[github-softwaremill-diffx]: https://github.com/softwaremill/diffx
[read-the-docs-diffx]: https://diffx-scala.readthedocs.io/

[illustration-hard-to-read]: https://github.com/michaelahlers/scala-guide/assets/2034877/9ff910c2-bee2-4b4d-ae07-f4ce5fceceaa
[illustration-easy-to-read]: https://github.com/michaelahlers/scala-guide/assets/2034877/e6b635a3-3ffd-4e15-8909-8105fc12467f