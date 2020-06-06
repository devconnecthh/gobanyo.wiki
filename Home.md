# GoBanyo Feedback

## About GoBanyo

GoBanyo is "The shower-bus for homeless people".

From their homepage:

> Every human has the right to wash himself. But not everyone is given the opportunity.
Homeless people do not have a shower to use. Just like everyone else, they do have the need for hygiene and self-care. But they cannot afford it. Not even in Germany.
>
> Not in Hamburg either. But we have a solution for this problem, because:
>
> The GoBanyo shower-bus is driving to locations where showers are needed. The use is free of charge and the guests receive free clean laundry.

_from [https://gobanyo.org/](https://gobanyo.org/en/gobanyo-waschen-ist-wurde/)_.

## About the project

To identify opportunities to improve the quality of service we want to provide a survey tool.

### Requirements

1. The survey SHOULD be fun to fill out
2. The survey MUST be accessible independently of language, visual impairments
3. The survey NOT use complex language
4. The survey MUST NOT require an internet connection
5. The application MAY require an internet connection to send survey data
6. The survey data MUST be protected (i.e. by a PIN)
7. The survey data SHOULD automatically contain the current location in a human readable format
8. The location MAY be automatically derived from the current GPS location
9. The survey content MAY later be changed by an administrator
10. The survey SHOULD be completed within 2 minutes

Requirement levels as defined in [RFC 2119](https://tools.ietf.org/html/rfc2119).

### Survey

- There MUST NOT be more than one question at the time
- Every question MUST have a submit button
- It SHOULD be possible to skip questions
- At the end of the survey, the following data MUST be stored: Answers, date&time, location

#### Zweck

- Erfassung der Qualität des Duscherlebnis
- Aufdecken von Verbesserungspotenzialen

#### Questions


### Solution (sketch / ideas)

- a PWA (Chrome) is installed on an Android Tablet, providing basic offline support
- 