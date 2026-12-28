# Introduction

I wanted to do my own implementations of Secure Hash Algorithms that are approved by [the Federal Information Processing Standards
publication 180-4](https://doi.org/10.6028/NIST.FIPS.180-4).

After taking a course in cryptography, I am intrigued to learn by doing the work in my own implementations. Plus, this will help me learn to
handle memory better than OpenSSL does.

# Implementation Details

The [Architecture Document](doc/slimsha-architecture.md) discusses the program design goals. As alluded in the name, this program is meant
to minimal in design. It's mainly a tool for command line and scripting use. No library implementation for this is planned.

# Bosie State Links

The implementation has to meet the requirements [in this
doc](https://docs.google.com/document/d/1kxSvo1gqUGeCo1h3yAUqiRqBN-qZQjuqcgoMoMm7tCo/edit?tab=t.0).
