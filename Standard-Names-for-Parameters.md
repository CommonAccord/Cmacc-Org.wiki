# CommonAccord Standard Keys: Transaction Parameters

Oct 30, 2026 · @James

## Purpose and scope

This list gives standard key names for transaction parameters: the deal-specific facts a form leaves open, such as party names, dates, prices, share counts, governing law and the options chosen. A form refers to them as `{Key}`; a deal file (a "binder") supplies the values.

The names come from the [Cmacc-Org](https://github.com/CommonAccord/Cmacc-Org/tree/master/Doc/G) library, mainly the [NVCA 2020](https://github.com/CommonAccord/Cmacc-Org/tree/master/Doc/G/NVCA/2020) model documents and their sample deal, [Binder/Acme-SeriesA](https://github.com/CommonAccord/Cmacc-Org/tree/master/Doc/G/NVCA/2020/Binder/Acme-SeriesA). Party and address details follow the shared records in [G/U](https://github.com/CommonAccord/Cmacc-Org/tree/master/Doc/G/U) and [G/AgtForm](https://github.com/CommonAccord/Cmacc-Org/tree/master/Doc/G/AgtForm).

Where the library uses more than one spelling, the list gives the most common one as the standard and notes the others as variants. Section names are covered in a companion document.

## Naming conventions

A parameter key is a dotted path: who or what it is about, then the attribute, then a suffix that says what kind of value it holds. For example, `SeriesA.PricePerShare.$` is a money amount and `ClosingDate.YMD` is a date.

- **Roots name the role, not the person.** Use `Company`, `Investor`, `Counsel`, never `Acme` or `StateStreet`. The binder attaches the real party: `Company.=[G/U/Who/acme_incorporated.md]`.
- **Repeated parties are numbered.** `Investor.1.`, `Investor.2.`, `Director.1.`; a generic two-party form uses `P1.` and `P2.`.
- **A document prefix scopes a value to one document in a binder.** `SPA.EffectiveDate.YMD` overrides `EffectiveDate.YMD` for the stock purchase agreement only. NVCA prefixes are `TermSheet`, `SPA`, `COI`, `IRA`, `Voting`, `ROFR`, `MRL`, `Indemn` and `CDA`.
- **Spell words out in CamelCase, with no spaces.** Hyphens appear inside established terms (`Form-S-3`, `PreMoney-Diluted`).

| Suffix | Holds | Example from the Acme binder |
| --- | --- | --- |
| `.YMD` | Date as YYYY-MM-DD | `ClosingDate.YMD=2022-12-29` |
| `.YMDHM` | Date and time, as text | `Closing.Time.YMDHM=12:00 noon, Eastern Time on {ClosingDate.YMD}` |
| `.$` | Money amount, with currency sign | `AmountRaised.$=$500,000` |
| `.#` | Count, in numerals | `Cap.Common.Outstanding.PreClosing.#=500,000` |
| `.%` | Percentage, in numerals | `SeriesA.Dividend.%=10%` |
| `.Number` | Number in words | `Board.Size.Number=five` |
| `.Number(#)` | Words then numerals | `Director.VotedByCommon.Number(#)=two (2)` |
| `.percent(%)` | Percentage, words then numerals | `ExistingInvestors.HoldShares.AtLeast.percent(%)=twenty percent (20%)` |
| `.days`, `.year`, `.Duration`, `.TimeSpan` | Period, as text | `No-Shop.Duration.days=30 days` |
| `.Name.Full` | Full name of a person or entity | `CEO.Name.Full=Charlene E. O’Connor` |
| `.Title` | Office or job title | `Signer.Title=President` |
| `.Email`, `.Phone`, `.Fax` | Contact details | `Email=info@acme.com` |
| `.Link`, `.Hyperlink` | URL or a link to a related document | `Provider.PrivacyPolicy.Hyperlink` |
| `.Handle` | Short name used in running text | `P1.Handle=Acme` |
| `.cl` | A clause: a phrase that drops into a sentence | `Competitor.DescriptionOfBusiness.cl=crispr-based genomics` |
| `.Yes/No` | An option switch; points to `.Yes` or `.No` | `CompanyKnows.ttCk9.Yes/No={CompanyKnows.ttCk9.Yes}` |
| `A/B` | A choice between named options; points to one | `FutureRound.RightIsFor.Investor/MajorInvestor=Major Investor` |

Keys with no suffix (`Shares`, `Investor`) are avoided for values. A bare word suffix after a range shows the expected input, as in `Registration.OnDemand.PeriodAfterTheClosing.Duration.3-5years=four years`.

## Parties and people

Each party is a role root that the binder points at a record in `G/U/Who`. Forms then read the same attributes from every party, so `{Company.Name.Full}` and `{Investor.1.Party.Name.Full}` work the same way.

### Party roles

| Key root | Who it is | Seen in |
| --- | --- | --- |
| `Company` | The issuer or principal business | All NVCA forms |
| `Investor.1.` … `Investor.n.` | Each investor; its own record sits under `Party.` | Binder `Center.md`, Investor files |
| `Investor.#` | Which investor a file describes | Investor files |
| `Director.1.` … `Director.n.` | Each director or board designee | Binder, Indemnification Agreement |
| `KeyHolder`, `KeyHolder.Rep.` | Founders and key holders, and their representative | Voting, ROFR |
| `Investor.Rep.` | The investors' representative | Binder |
| `Company.Counsel`, `Investors.Counsel`, `DraftingCounsel` | Law firms | SPA, Term Sheet, Binder |
| `CEO`, `President` | Company officers | Company file |
| `Designee`, `OtherIndemnitor`, `ObserverRight.Holder`, `PrincipalInvestigator` | Other named persons | Investor files, IRA, License Term Sheet |
| `P1`, `P2`, `P3` | Generic parties in a two- or three-party agreement | Many forms across G |
| `Provider`, `Customer`, `Vendor`, `Recipient`, `Seller`, `Buyer` | Role-named parties | Service, supply and NDA forms |

### Party attributes

| Key (under the party root) | Holds | Example |
| --- | --- | --- |
| `Name.Full` | Name as it appears in the agreement | `State Street Corporation` |
| `Name.Given`, `Name.Inc` | An entity's name and its corporate ending | `Acme`, `Incorporated` |
| `Name.First`, `Name.Middle`, `Name.Last` | A person's names | `Alison`, `Andrews` |
| `Handle` | Short name used in the text | `Acme` |
| `Personality.type`, `Personality.type.a` | Kind of legal person, without and with an article | `a Delaware corporation` |
| `ELF.Code` | ISO 20275 entity legal form code | `XTIQ` |
| `Adr.` | Address (see below) | `Adr.=[G/U/Place/US/MA/Suffolk/Boston/Geo]` |
| `Register.Adr.`, `Register.Agent.`, `Register.Account.#` | Registered office, agent and company number | Wilmington, DE |
| `Email`, `Phone`, `Fax` | Contact details | `info@acme.com` |
| `Signer.`, `Signer.Title` | Who signs for an entity, and their title | `Signer.Title=President` |
| `Notice.Name.Full`, `Notice.Title` | Who receives notices | `Eleanor Eland`, `Vice President` |
| `Contact.Name.Full`, `Contact.Email` | Day-to-day contact | `Andreas Andros` |
| `Sign.YMD` | Date this party signs | `Party.Sign.YMD=2023-01-24` |

### Address keys

Addresses are inherited down a place path, such as `G/U/Place/US/DE/New_Castle/Wilmington/Geo`, so a record only states what is new at its level.

| Key | Holds |
| --- | --- |
| `Street.#`, `Street.Name`, `Suite` | Street address |
| `City`, `County`, `State`, `ST`, `Zip` | Locality, with `ST` the two-letter state code |
| `Nation` | Country name |
| `State.the` | "the State of Delaware" (or Commonwealth) |
| `JurisdictionName`, `Law.Corp.Title` | Name of the jurisdiction and its corporate statute |

### Ready-made blocks

Shared ID files build common phrases from those attributes, so forms seldom assemble them by hand. Under a party root: `N,E,A` (name, entity type and address in one line), `N/A/T/E` (name, address, phone, email as a block), `Adr.1,2,3` and `Adr.1/2/3` (address on one line or three), `Notice.Block` and `Sign.Block`. A language prefix picks the national version: `Company.US.N,E,A`, `FR.Personality.type`.

## Dates and periods

A date that one document sets and others repeat is defined once at the binder level. For example, `Adoption.EffectiveDate.YMD={ClosingDate.YMD}` makes the Voting Agreement adoption date follow the closing. Periods are written out as text, because forms print them as words ("thirty (30) days").

### Dates

| Key | Meaning | Example |
| --- | --- | --- |
| `EffectiveDate.YMD` | Date the agreement takes effect; the most-used parameter in G | `2022-12-05` |
| `ClosingDate.YMD` | Closing date | `2022-12-29` |
| `Closing.Time.YMDHM` | Time and place of closing | `12:00 noon, Eastern Time on {ClosingDate.YMD}` |
| `OfferExpires.YMD` | Date an offer or term sheet lapses | `2022-12-24` |
| `Sign.YMD`, `<Party>.Sign.YMD` | Signature date, overall or per party | `Party.Sign.YMD=2023-01-24` |
| `<Doc>.EffectiveDate.YMD` | Effective date of one document in a binder | `IRA.EffectiveDate.YMD` |
| `Prior.<Doc>.EffectiveDate.YMD` | Date of a prior agreement being replaced | `Prior.Voting.EffectiveDate.YMD` |
| `Term.End.YMD`, `Contract.Life.EndDate.YMD` | End of the contract term | `2025-12-31` |
| `IncorporationDate.YMD` | Company's date of incorporation | `2019-02-03` |
| `FinancialStatement.MostRecent.YMD`, `FinancialStatement.FiscalYearEnd.YMD` | Financial statement dates | `2022-09-30` |
| `Financial.Quarter.FirstAfterClosing.EndDate.YMD` | First reporting quarter end | `2023-03-31` |

### Periods

| Key | Meaning | Example |
| --- | --- | --- |
| `<Topic>.Duration.days` | A period in days | `No-Shop.Duration.days=30 days` |
| `<Topic>.Duration.year` | A period in years | `Noncompete.KeyEmployee.Duration.year=one year` |
| `Conf.Life.TimePeriod.Duration` | How long confidentiality lasts | `three years` |
| `Term.Initial.Months.#`, `Term.Extension.Automatic.Months.#` | Initial term and automatic renewal, in months | `6 and 3` |
| `Life.Renew.TimeSpan`, `Life.Renew.DeclineNotice.TimeSpan` | Renewal period and notice to stop renewal | `set per deal` |
| `Notice.Cure.Period.days` | Time allowed to cure after notice | `32 consecutive calendar days` |
| `<Doc>.<Topic>.days` | A deadline inside one document | `IRA.Register.ByDemand.Delay.ByCompany.days=sixty (60) days` |

Variants seen: `Effective_Date`, `effectiveDate`, `DateSignature.YMD` and `AGT.Effective.YMD`. The standard form is `EffectiveDate.YMD`.

## Money, shares and capitalization

Capitalization lives in its own file, attached under `Cap.` (`Cap.=[…/Company-Cap.md]`), so every NVCA form reads the same numbers. Inside it, keys run class, then measure, then timing, as in `Common.Outstanding.PreClosing.#`; forms cite them as `{Cap.Common.Outstanding.PreClosing.#}`.

### Capitalization (under `Cap.`)

| Key | Meaning | Example |
| --- | --- | --- |
| `Series.Name.Full` | Name of the series being sold | `Series A Preferred Stock` |
| `Common.Authorized.#`, `Common.Authorized.Number` | Authorized common shares, in numerals and in words | `5,000,000`, `Five Million` |
| `Common.Authorized.PreClosing.#`, `Common.Outstanding.PreClosing.#` | Common authorized and outstanding before closing | `10,000,000`, `500,000` |
| `Common.ParValue.$` | Par value of common stock | `$0.001` |
| `Common.StockOption.Plan.Title` | Name of the option plan | `Acme Stock Option Plan` |
| `Common.StockOption.Pool.Total.#`, `…Issued.#`, `…Available.#`, `…SubjectToOption.#` | Option pool size and its use | `5,000,000` |
| `EmployeeOptionPool.%` | Option pool, as a percentage | `10%` |
| `Preferred.Authorized.#`, `Preferred.Authorized.PreClosing.#`, `Preferred.DesignatedSeriesA.PreClosing.#` | Authorized and designated preferred | `5,000,000` |
| `SeriesA.PricePerShare.$`, `SeriesA.ParValue.$` | Price and par value of the new series | `$1.00`, `$0.001` |
| `SeriesA.AdditionalShares.Quantity.#` | Shares that may be sold at later closings | `1,000,000` |
| `SeriesA.Dividend.%`, `SeriesA.DividendsPerYear.%` | Dividend rate | `10%`, `8%` |
| `SeriesA.LiquidationPreference.OPP-Multiple.#` | Liquidation preference, as a multiple of the original purchase price | `three` |
| `SeriesA.ConversionMandatory.QPO.Proceeds.AtLeast.$` | Minimum IPO proceeds that force conversion | `$10,000,000` |
| `SeriesA.DeemedLiquidation.RequisitHolders.ToWaive.%` | Holders needed to waive a deemed liquidation | `60%` |

### Deal economics (binder level)

| Key | Meaning | Example |
| --- | --- | --- |
| `AmountRaised.$` | Total raised in the round | `$500,000` |
| `AmountRaised.ConvertSAFEs.$` | Part of the round from converting SAFEs | `$200,000` |
| `AmountRaised.ForClosingAtLeast.NumberOfShares.#` | Minimum shares sold at the first closing | `300,000` |
| `Valuation.PreMoney-Diluted.$`, `Valuation.PostMoney-Diluted.$` | Fully diluted valuations | `$3,000,000`, `$3,300,000` |
| `MajorInvestor.PurchaseAtLeast.$` | Investment needed to be a Major Investor | `$50,000` |
| `Investors.Counsel.Fee.Max.$` | Cap on investors' legal fees paid by the company | `$30,000` |
| `Shares.#`, `Shares.%`, `Shares.$` (per investor) | One investor's shares, stake and price paid | `100,000`, `10%`, `$100,000` |

Other forms in G follow the same pattern: `Post-MoneyValueCap.$` and `PurchaseAmount.$` in SAFEs, `Note.Principal.$` in notes, and `Liability.Provider.Limit.Cap.$` in service agreements. Thresholds are named for the test they set, such as `SeriesAApprovalRequired.ForTotalDebtMoreThan.$=$1,000,000`.

## Governing law and disputes

Governing law and the courts are set by pointing a root at a place record, not by typing the state: `Law.=[G/U/Place/US/DE/Geo]` and `DisputeForum.US.StateCourt.=[G/U/Place/US/DE/New_Castle/Wilmington/Geo]`. Forms then read the place's own keys, so `{Law.State.the}` prints "the State of Delaware".

| Key | Meaning | Example |
| --- | --- | --- |
| `Law.` | Place whose law governs | `Law.=[G/U/Place/US/DE/Geo]` |
| `Law.State.the`, `Law.State`, `Law.Nation` | Governing jurisdiction, read from the place | `the State of Delaware` |
| `Law.County`, `Law.City`, `Law.Province`, `Law.Jurisdiction` | Finer or non-US jurisdiction names | Set by the place record |
| `Law.Corp.Title` | Corporate statute of that state | `Delaware General Corporation Law` |
| `DisputeForum.US.StateCourt.` | Place of the state courts | Wilmington, New Castle County |
| `DisputeForum.US.DistrictCourt.JudicialDistrict.Name` | Federal judicial district | `Delaware` |
| `Dispute.Forum.cl`, `Forum.cl`, `Venue.cl` | Forum clause ready to drop into text | `the state and federal courts sitting for {State.the}` |
| `Arbitration.Institution.Name` | Arbitral institution, where arbitration applies | Set per deal |

The place file supplies the forum phrase too: `G/U/Place/US/Geo` defines `Forum.cl`, so a form can use `{Law.Forum.cl}` without writing the courts itself.

## Options and choices

A form offers a choice by defining every option under one stem; the deal file picks one by pointing the selector key at it. The form's own default is whatever the selector points to in the form.

| Pattern | How it works | Example |
| --- | --- | --- |
| `<Stem>.Yes/No` with `<Stem>.Yes` and `<Stem>.No` | Turns a phrase on or off; `.No` is usually `</>` (empty) | `PayBySecurities.Interest.Yes=, including interest` |
| `<Stem>.A/B` | Picks one of two or more named wordings | `Investor/Major_Investor`, `CompanyKnows.Actual/afterInvestigation={CompanyKnows.afterInvestigation}` |
| `<Stem>.Y/N/A` | Yes, no, or not applicable | `IRA.Company.Q.Redemption.NoneFor5%InLast2Years.Y/N/A` |
| `<Section>.sec={<Section>.<Variant>.sec}` | Picks a whole alternative section | `TermSheet.Charter.Dividend.sec={TermSheet.Charter.Dividend.CumulativeSpecified.sec}` |
| `<Section>.Alt1.sec`, `.Alt2.sec` | Numbered alternatives where the options have no natural names | `COI.Stock.Preferred.MandatoryConversion.sec={COI.Stock.Preferred.MandatoryConversion.Alt1.sec}` |
| Range in the key name | Shows the expected input range | `Registration.Form-S-3.AtLeastShareholdersOf.10-30%=20%` |

Two markers are used for unsettled or empty values:

- `</>` stands for an empty value. It is also used where a value must begin with a space, since the parser drops a leading space.
- `???` marks a value still to be decided, as in the State Street investor file.

## Document-level keys

A few keys describe the document rather than the deal, but a binder often sets them.

| Key | Meaning | Example |
| --- | --- | --- |
| `Ti`, `Doc.Ti` | Document title, and the form of it printed in the heading | `Series A Preferred Stock Purchase Agreement` |
| `<Doc>.Ti` | Title of another document in the binder, for cross-mentions | `{SPA.Ti}` |
| `<Doc>.Link` | Link to a related document, used in exhibits | `COI.Link`, `MRL.Link`, `Voting.Link` |
| `Annex.<Name>.Xnum` | Letter or number of an exhibit | `Annex.Purchasers.Xnum` → A |
| `Form.RevisionDate.YMD` | Revision date of the form itself | Set in the form |
| `MessageToUser`, `Doc.GUID` | Banner text and identifier shown above the rendered document | Set per deal |
| `!!!` | Link prefix for cross-references (`#` on the site) | `!!!=#` |
| `DefT.<Term>`, `_<Term>` | Where a defined term is defined, and links to that definition | `{DefT.Agreement}`, `{_Company}` |

A term that changes with the deal, such as the series name, is set by pointing the generic term at the specific one: `Series_?_Preferred_Stock={_Series_A_Preferred_Stock}`.

## Sources

Key names were taken from the files below as they stood on 30 October 2026. Frequencies come from a count of `{…}` references across all 202 folders in `Doc/G`.

- [Doc/G](https://github.com/CommonAccord/Cmacc-Org/tree/master/Doc/G): the full library
- [NVCA 2020](https://github.com/CommonAccord/Cmacc-Org/tree/master/Doc/G/NVCA/2020): Term Sheet, SPA, COI, IRA, Voting, ROFR, MRL and Indemnification forms
- [Binder/Acme-SeriesA/Center.md](https://github.com/CommonAccord/Cmacc-Org/blob/master/Doc/G/NVCA/2020/Binder/Acme-SeriesA/Center.md): deal parameters and option choices
- [Binder/Acme-SeriesA/Company-Cap.md](https://github.com/CommonAccord/Cmacc-Org/blob/master/Doc/G/NVCA/2020/Binder/Acme-SeriesA/Company-Cap.md): capitalization keys
- [SPA/Form/0.md](https://github.com/CommonAccord/Cmacc-Org/blob/master/Doc/G/NVCA/2020/SPA/Form/0.md): parameters as a form uses them
- [G/U/Who](https://github.com/CommonAccord/Cmacc-Org/tree/master/Doc/G/U/Who) and [G/U/Place](https://github.com/CommonAccord/Cmacc-Org/tree/master/Doc/G/U/Place): party and place records
- [G/AgtForm/00/ID/0.md](https://github.com/CommonAccord/Cmacc-Org/blob/master/Doc/G/AgtForm/00/ID/0.md): composite name and address blocks
