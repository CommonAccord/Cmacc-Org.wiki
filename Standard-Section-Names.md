# CommonAccord Standard Keys: Section Names

Oct 30, 2026 · @James

## Purpose and scope

This list gives standard key names for the sections of a CommonAccord form, such as `Misc.Sever` for severability or `Conf` for confidentiality. Using the same name for the same provision lets a binder override, share or compare that provision across documents.

The names come from the [Cmacc-Org](https://github.com/CommonAccord/Cmacc-Org/tree/master/Doc/G) library, mainly the [NVCA 2020](https://github.com/CommonAccord/Cmacc-Org/tree/master/Doc/G/NVCA/2020) forms. Where the library uses two spellings for one provision, the list picks the one used by more forms and names the other as a variant. Transaction parameters (names, dates, amounts) are covered in the companion document, [CommonAccord Standard Keys: Transaction Parameters](https://claude.ai/artifact/Uh3GM42KixjLfNvLt82Myd).

## How section keys are built

A section key names the subject of the provision, never its number. Numbers come from the list that holds the section, so a section keeps its key when the document is renumbered.

| Key | Holds |
| --- | --- |
| `<Name>.Ti` | The section heading |
| `<Name>.sec` | The section text, or the list built from its subsections |
| `<Name>.Sec` | Heading and text together, built by `G/Z/Base` |
| `<Name>.0.sec`, `<Name>.00.sec` | Lead-in before the subsections, and closing text after them |
| `<Name>.1.sec`, `<Name>.2.sec` … | Numbered subsections; `<Name>.1.1.sec` goes one level down |
| `<Name>.xlist` | An explicit list of named subsections, such as `{CompanyRep.IP.Sec}` |
| `<Name>.=[G/Z/ol-a/s3]` | Layout: which list style and how many subsections |
| `<Name>.Xnum` | The section's number, for cross-references |
| `<Name>.Alt1.sec`, `<Name>.<Variant>.sec` | Alternative wordings a deal file can select |

For example, from the SPA:

```
Purchase.Closing.Ti=Closing; Delivery
Purchase.Closing.1.sec=The initial purchase and sale of the Shares shall take place remotely …
Purchase.Closing.2.sec=At each Closing, the Company shall deliver to each Purchaser …
Purchase.Closing.=[G/Z/ol-a/s2]
```

Naming rules seen across the library:

- **Nest by parent.** A section's key starts with its article: `CompanyRep.IP`, `Register.ByDemand`, `Misc.Sever`.
- **Use short CamelCase nouns.** Abbreviations are common and stable: `Def`, `Conf`, `Misc`, `Sever`, `Assign`, `Rep`, `Cond`.
- **Keep acronyms in capitals.** `IP`, `FCPA`, `CFIUS`, `SBA`.
- **Join compound subjects with a hyphen.** `Amend-Waive`, `Tax-Return`, `Lock-Up`.
- **Name the provision the same in every document.** `Misc.Sever` is severability in the SPA, IRA, ROFR and Voting Agreement alike.

## Document frame

The frame keys hold the parts every agreement has around its operative sections, in reading order.

| Key | Holds | Example | Variants |
| --- | --- | --- | --- |
| `Doc` | The whole rendered document | `Doc={Head.Sec}<br>{sec}{Foot.Sec}` | `Document`, `r00t`, `Model.Root` |
| `Ti`, `Doc.Ti` | Title, and the heading form of it | `Doc.Ti=<span style='text-transform:uppercase'>{Ti}</span>` |  |
| `Head.Sec`, `Foot.Sec` | Material printed above or below the body | Header banner, footer |  |
| `Preamble` | Introduction before the parties | `Preamble.Ti=Preamble` | `Intro` |
| `This.sec` | Opening line naming the agreement and parties | `THIS {Doc.Ti} (the “Agreement”) is made …` |  |
| `Among` | Parties block, built from party records | `Among.Ti=By and Between:` |  |
| `Why` | Recitals | `Why.Ti=RECITALS` | `heading also "Recitals" or "Whereas:"` |
| `Purpose` | Purpose of the agreement | `Purpose.Ti=Purpose` |  |
| `That.sec` | Words of agreement | `That.sec=The parties hereby agree as follows:` | `NOW, THEREFORE …` versions |
| `Def` | Definitions article | `Def.Ti=Definitions` |  |
| `Misc` | General provisions (next section) | `Misc.Ti=Miscellaneous` | `General` |
| `Witness.sec` | Testimonium | `IN WITNESS WHEREOF, the parties have executed …` |  |
| `By`, `Sign` | Signature blocks | `By.Ti=Signature` |  |
| `Annex.1` … `Annex.n` | Exhibits, listed under `Annex` | `Annex.1.Ti=Exhibit A - SCHEDULE OF PURCHASERS` | `Exh.A` |
| `Schedule.A`, `Schedule.B` | Schedules of parties | `Schedule.A.Ti=INVESTORS` |  |
| `FtNt` | Footnotes | `FtNt.Ti=Footnotes` |  |

In the NVCA forms the body is `sec={0.sec}{xlist}{00.sec}`: `0.sec` holds `This.sec` and `That.sec`, and `xlist` lists the articles.

## General provisions (Misc)

General provisions sit under `Misc.`, one key per provision. The standard key is the one most NVCA 2020 forms use; the variants are other keys found for the same provision. In the column of forms, IRA is the Investors' Rights Agreement, ROFR the Right of First Refusal and Co-Sale Agreement, and Voting the Voting Agreement.

| Standard key | Heading | NVCA 2020 forms | Variants |
| --- | --- | --- | --- |
| `Misc.Assign` | Successors and Assigns | SPA, IRA, ROFR |  |
| `Misc.GoverningLaw` | Governing Law | SPA, ROFR, Voting | `Law`, `GoverningLaw` (Indemnification Agreement) |
| `Misc.Counterpart` | Counterparts | SPA |  |
| `Misc.Titles` | Titles and Subtitles | SPA, ROFR, Voting | `Headings` (Indemnification Agreement) |
| `Misc.Notice` | Notices | SPA (shared text in `Share/Sec/Notice`) | `Notice` (Voting, Indemnification Agreement) |
| `Misc.Amend-Waive` | Amendment; Waiver and Termination | IRA, ROFR | `AmendAndWaive` (SPA), `Amend`, `ConsentToAmend` (Voting), `Amend-Waive` (Indemnification Agreement) |
| `Misc.Waive` | Delays or Omissions | SPA, Voting | `Delay` (ROFR), `Delay-Omission` (IRA) |
| `Misc.Sever` | Severability | SPA, IRA, ROFR, Voting | `Sever` (Indemnification Agreement) |
| `Misc.EntireAgreement` | Entire Agreement | IRA, ROFR, Voting | `EntireAgt` (SPA), `Entire` |
| `Misc.Dispute` | Dispute Resolution | SPA, IRA (shared text in `Share/Sec/Dispute`) |  |
| `Misc.Expenses` | Fees and Expenses | SPA | `CostOfEnforcement` (Voting) |
| `Misc.AttyFee` | Attorneys’ Fees | SPA |  |
| `Misc.Injunction` | Specific Performance | ROFR | `Remedy.Injunction` (Voting) |
| `Misc.AggregationOfStock` | Aggregation of Stock | IRA, ROFR, Voting |  |
| `Misc.StockSplit` | Stock Splits, Dividends and Recapitalizations | ROFR, Voting |  |
| `Misc.AdditionalInvestors` | Additional Investors | IRA, ROFR | `AdditionalParties` (Voting), `AdditionalKeyHolder` (ROFR) |
| `Misc.Life` | Term | ROFR | `Life` (Voting, top level) |
| `Misc.EffectOnPriorAgreement` | Effect on Prior Agreement | ROFR |  |
| `Misc.SurvivalOfWarranties` | Survival of Warranties | SPA |  |
| `Misc.FindersFee` | No Finder’s Fees | SPA |  |
| `Misc.SecuritiesLaw` | Corporate Securities Law | SPA |  |
| `Misc.CancelClosing` | Termination of Closing Obligations | SPA |  |
| `Misc.NoCommitmentToFurtherFund` | No Commitment for Additional Financing | SPA |  |
| `Misc.WaiveCounselConflict` | Waiver of Conflicts | SPA |  |
| `Misc.FurtherAssurance` | Further Assurances | Voting |  |
| `Misc.MannerOfVoting` | Manner of Voting | Voting |  |
| `Misc.ShareLegend` | Share Certificate Legend | Voting | `Legend` (ROFR, top level) |
| `Misc.ShareTransfer` | Transfers | Voting |  |
| `Misc.KeyHolderRepIsOwner` | Ownership | ROFR |  |
| `Misc.ForceMajeure` | Force Majeure | None (3 other forms in G) |  |

The same names recur outside NVCA. Across all of `Doc/G`, the most used are `Misc.Sever` (8 forms), `Misc.EntireAgreement` (7), `Misc.Notice` and `Misc.Assign` (6 each) and `Misc.Amend` (5).

## Common operative sections

These top-level names recur across commercial agreements in G, mainly the NDA, license, master-services and WorldCC forms. The count is the number of files in `Doc/G` that give the key a heading.

### Confidentiality

| Standard key | Usual heading | Files | Variants |
| --- | --- | --- | --- |
| `Conf` | Confidentiality | 8 | `Engage` (10 files) is a separate subsection for the recipient's obligations, headed "Confidentiality Engagement" |
| `ConfInfo` | Confidential Information | 5 |  |
| `Except` | Information Not Covered | 7 | `Exclude` |
| `Use` | Use of Information | 4 |  |
| `Copy` | Copies of Information Made by Recipient | 4 |  |
| `Circulate` | Circulation of Information by Recipient | 4 |  |
| `WarnPersonnel` | Notice to Personnel | 4 |  |
| `Return` | Return or Destruction of Information | 7 |  |
| `Endure` | Term of Confidentiality Engagements | 4 |  |

### Scope and commercial terms

| Standard key | Usual heading | Files | Variants |
| --- | --- | --- | --- |
| `Purpose` | Purpose | 10 |  |
| `Scope` | Scope | 4 |  |
| `Deal` | Business points | 4 |  |
| `Service` | Services | 3 |  |
| `Staff` | Staffing | 3 |  |
| `Fee` | Fees | 6 |  |
| `IP` | Intellectual Property / Ownership | 10 |  |
| `License` | License | 6 | `Grant` |
| `Privacy` | Privacy | 4 |  |
| `Publicity` | Publicity | 5 |  |
| `Monitor` | Monitoring | 5 |  |

### Term, risk and remedies

| Standard key | Usual heading | Files | Variants |
| --- | --- | --- | --- |
| `Life` | Term and Termination | 12 | `Term` (7), `Termination` (3) |
| `Survive` | Surviving Terms | 3 |  |
| `Rep` | Representations and Warranties | 6 |  |
| `Indemnify` | Indemnification | 3 |  |
| `Limit` | Limitation of Liability / Disclaimers | 3 |  |
| `Remedy` | Remedies | 3 |  |
| `Injunction` | Injunctions | 7 |  |

### Relationship, law and disputes

| Standard key | Usual heading | Files | Variants |
| --- | --- | --- | --- |
| `Relate` | Relationship | 7 |  |
| `Notice` | Notices | 12 | `Misc.Notice` |
| `Dispute` | Disputes / Dispute Resolution | 11 | `Misc.Dispute` |
| `Law` | Applicable Law | 6 | `GoverningLaw`, `LawAndJurisdiction`, `LawAndForum` |
| `Forum` | Exclusive Forum / Jurisdiction | 4 |  |
| `Amend` | Amendment | 9 | `Amend-Waive` |
| `Interprete` | Interpretation | 4 |  |

In a long agreement these usually move under `Misc.` (for example `Misc.Notice`). In a short one they stay at the top level. The subject name stays the same either way.

## NVCA 2020 financing sections

Each NVCA 2020 form is listed in document order. A full key is the article key, a dot, then the subsection key, as in `CompanyRep.IP` or `Register.ByDemand`. The `Misc` subsections are explained under General provisions above.

### Stock Purchase Agreement (`SPA`)

| Article key | Heading | Subsection keys |
| --- | --- | --- |
| `Purchase` | Purchase and Sale of Preferred Stock | `Sale`, `Closing`, `UseOfProceeds`, `AdditionalShares` |
| `CompanyRep` | Representations and Warranties of the Company | `Organization`, `Capital`, `Subsidiary`, `Authorize`, `Issuance`, `Government-Consent`, `Litigation`, `IP`, `Comply-Instruments`, `Agreements`, `Transactions`, `Registration`, `Property`, `FinancialStatement`, `Changes`, `Employee`, `Tax-Return`, `Insurance`, `Employee-Agreements`, `Permits`, `Corporate-Documents`, `83-b`, `RPHC`, `Environment`, `SmallBusinessStock`, `SmallBusinessConcern`, `FCPA`, `DataPrivacy`, `ExportControl`, `CFIUS`, `Clinical`, `FDA-Approvals`, `FDA-Regulation`, `Disclosure` |
| `PurchaserRep` | Representations and Warranties of the Purchasers | `Authorize`, `ForOwnAccount`, `WellInformed`, `RestrictedSecurities`, `NoPublicMarket`, `ShareLegends`, `AccreditedInvestor`, `InvestorNonUS`, `CFIUS`, `NonSolicitation`, `InterPurchaserExculpation`, `Residence`, `NoteConvert` |
| `PurchaserCond` | Conditions to the Purchasers’ Obligations at Closing | `CompanyReps`, `CompanyComply`, `CompanyCertify`, `GovApprovals`, `CompanyCounselOpinion`, `Board`, `IndemnificationAgt`, `InvestorRightsAgt`, `FirstRefusal`, `VotingAgt`, `RestatedCertificate`, `SecretaryCertificate`, `Documentation`, `NumberOfShares`, `ManagementRights`, `SBA` |
| `CompanyCond` | Conditions of the Company’s Obligations at Closing | `PurchaserReps`, `PurchaserComply`, `GovApprovals`, `InvestorRightsAgt`, `FirstRefusal`, `VotingAgt`, `NumberOfShares` |
| `Misc` | Miscellaneous | `SurvivalOfWarranties`, `Assign`, `GoverningLaw`, `Counterpart`, `Titles`, `Notice`, `FindersFee`, `Expenses`, `AttyFee`, `AmendAndWaive`, `Sever`, `Waive`, `EntireAgt`, `SecuritiesLaw`, `CancelClosing`, `Dispute`, `NoCommitmentToFurtherFund`, `WaiveCounselConflict` |

### Investors’ Rights Agreement (`IRA`)

| Article key | Heading | Subsection keys |
| --- | --- | --- |
| `Def` | Definitions | One key per defined term, such as `Affiliate`, `Board_of_Directors`, `Competitor` |
| `Register` | Registration Rights | `ByDemand`, `ByCompany`, `Underwriting`, `CompanyDuty`, `HolderInformation`, `Expense`, `NoInjunction`, `Indemnification`, `Report`, `SubsequentRegistration`, `MarketStandoff`, `Transfer`, `Termination` |
| `InvestorAccess` | Information and Observer Rights | `FinancialStatements`, `Inspection`, `ObserverRight`, `Termination`, `Conf`, `Foreigner`, `Waive` |
| `FutureStock` | Rights to Future Stock Issuances | `FirstOffer`, `Terminate`, `Foreigner` |
| `Other` | Additional Covenants | `Insurance`, `EmployeeAgreement`, `EmployeeStock`, `QualifiedSBStock`, `DirectorApproval`, `BoardMatters`, `SuccessorIndemnification`, `CounselExpense`, `Indemnification`, `VC-Liberty`, `Anti-Harassment`, `FCPA`, `Cybersecurity`, `RealPropertyHoldingCompany`, `CFIUS`, `TerminateCovenants` |
| `Misc` | Miscellaneous | `Assign`, `GoverningLaw`, `Counterpart`, `Titles`, `Notice`, `Amend-Waive`, `Sever`, `AggregationOfStock`, `AdditionalInvestors`, `EntireAgreement`, `Dispute`, `Delay-Omission` |

### Voting Agreement (`Voting`)

| Article key | Heading | Subsection keys |
| --- | --- | --- |
| `Board` | Voting Provisions Regarding the Board | `Shares`, `Who`, `Blank`, `Removal`, `NoLiability` |
| `IncreaseCommon` | Vote to Increase Authorized Common Stock |  |
| `DragAlong` | Drag-Along Right | `Def`, `Engage`, `Cond`, `Restriction` |
| `Remedy` | Remedies | `CompanyBestEffort`, `PowerOfAttorney`, `Injunction`, `Cumulative` |
| `BadActor` | “Bad Actor” Matters | `Def`, `506DisqualificationRep`, `506DisqualificationCare` |
| `Life` | Term |  |
| `Misc` | Miscellaneous | `AdditionalParties`, `ShareTransfer`, `Assign`, `GoverningLaw`, `Counterpart`, `Titles`, `Notice`, `ConsentToAmend`, `Waive`, `Sever`, `EntireAgreement`, `ShareLegend`, `StockSplit`, `MannerOfVoting`, `FurtherAssurance`, `Dispute`, `CostOfEnforcement`, `AggregationOfStock` |

### Right of First Refusal and Co-Sale Agreement (`ROFR`)

| Article key | Heading | Subsection keys |
| --- | --- | --- |
| `Def` | Definitions |  |
| `Core` | Agreement Among the Company, the Investors and the Key Holders | `FirstRefusal`, `CoSale`, `FailureToComply`, `ForeignPerson` |
| `Exempt` | Exempt Transfers | `Transfer`, `Offering`, `Transferee` |
| `Legend` | Legend |  |
| `Lock-Up` | Lock-Up | `Agreement`, `StopTransfer` |
| `Misc` | Miscellaneous | `Life`, `StockSplit`, `KeyHolderRepIsOwner`, `Dispute`, `Notice`, `EntireAgreement`, `Delay`, `Amend-Waive`, `Assign`, `Sever`, `AdditionalInvestors`, `GoverningLaw`, `Titles`, `Counterpart`, `AggregationOfStock`, `Injunction`, `EffectOnPriorAgreement` |

### Certificate of Incorporation (`COI`)

| Article key | Heading | Subsection keys |
| --- | --- | --- |
| `Common` | Common Stock | `General`, `Voting` |
| `Preferred` | Preferred Stock | `Dividend`, `Liquidate`, `DeemedLiquidation`, `Voting`, `OptionalConversion`, `MandatoryConversion`, `Redemption`, `RedeemedShares`, `Waive`, `Notice` |

### Term Sheet (`TermSheet`)

The Term Sheet's articles are named after the document each term goes into, so `TermSheet.IRA.Registration` summarizes the IRA's `Register` article.

| Article key | Heading | Subsection keys |
| --- | --- | --- |
| `Offer` | Offering Terms | `SeriesA`, `ClosingDate`, `ClosingCondition`, `Investor`, `Raise`, `Valuation` |
| `Charter` | Charter | `Dividend`, `Liquidation`, `Voting`, `SeriesAApprovalRequired`, `OptionalConversion`, `AntiDilution`, `ConversionMandatory`, `Pay2Play`, `Redemption` |
| `SPA` | Stock Purchase Agreement | `CompanyRep`, `CFIUS`, `Counsel` |
| `IRA` | Investors’ Rights Agreement | `Registration`, `Manage-Info`, `FutureRound`, `PreferredDirectorApproval`, `Noncompete`, `NDA-Solicit-Assign`, `DirectorProtection`, `EmployeeStock`, `Pre-CFIUS`, `Springing-CFIUS`, `InvestorNotAccessDefenseInfo`, `NVCA-Model` |
| `ROFR` | Right of First Refusal/Co-Sale Agreement |  |
| `Voting` | Voting Agreement | `Board`, `DragAlong` |
| `Other` | Other Matters | `FounderStockVesting`, `ExistingPreferred`, `NoShop`, `Expiration` |

### Indemnification Agreement (`Indemn`)

This form puts every provision at the top level, with no `Misc` article.

| Article key | Heading |
| --- | --- |
| `IndemnifyIndemnitee` | Indemnity of Indemnitee (subsections `ClaimsByOthers`, `ClaimsByCompany`, `IfSuccessful`, `AppointingStockholder`, `Proportionate`) |
| `AdditionalIndemnity` | Additional Indemnity |
| `Contribution` | Contribution |
| `WitnessExpense` | Indemnification for Expenses of a Witness |
| `ExpenseAdvance` | Advancement of Expenses |
| `Procedure-Presumption` | Procedures and Presumptions for Determination of Entitlement to Indemnification |
| `IndemniteeRemedy` | Remedies of Indemnitee |
| `Subrogation` | Non-Exclusivity; Survival of Rights; Insurance; Primacy of Indemnification; Subrogation |
| `IndemnityException` | Exception to Right of Indemnification |
| `Duration` | Duration of Agreement |
| `SecurityDeposit` | Security |
| `Enforcement` | Enforcement |
| `Def` | Definitions |
| `Sever` | Severability |
| `Amend-Waive` | Modification and Waiver |
| `ReportByIndemnitee` | Notice By Indemnitee |
| `Notice` | Notices |
| `Counterpart` | Counterparts (reuses the SPA's Misc.Counterpart) |
| `Headings` | Headings |
| `GoverningLaw` | Governing Law and Consent to Jurisdiction |

The SPA takes its Notice, Dispute and Assign text from `G/NVCA/2020/Share/Sec`, so other forms can reuse those provisions under the same keys.

## Sources

Section keys and headings were read from the files below as they stood on 30 October 2026. File counts come from a search of every `.Ti` key across the 202 folders in `Doc/G`.

- [Doc/G](https://github.com/CommonAccord/Cmacc-Org/tree/master/Doc/G): the full library
- [NVCA 2020](https://github.com/CommonAccord/Cmacc-Org/tree/master/Doc/G/NVCA/2020): the forms listed above
- [SPA/Form/0.md](https://github.com/CommonAccord/Cmacc-Org/blob/master/Doc/G/NVCA/2020/SPA/Form/0.md), [IRA/Form/0.md](https://github.com/CommonAccord/Cmacc-Org/blob/master/Doc/G/NVCA/2020/IRA/Form/0.md), [Voting/Form/0.md](https://github.com/CommonAccord/Cmacc-Org/blob/master/Doc/G/NVCA/2020/Voting/Form/0.md), [ROFR/Form/0.md](https://github.com/CommonAccord/Cmacc-Org/blob/master/Doc/G/NVCA/2020/ROFR/Form/0.md), [COI/Form/0.md](https://github.com/CommonAccord/Cmacc-Org/blob/master/Doc/G/NVCA/2020/COI/Form/0.md), [TermSheet/Form/0.md](https://github.com/CommonAccord/Cmacc-Org/blob/master/Doc/G/NVCA/2020/TermSheet/Form/0.md), [Indemn/Form/0.md](https://github.com/CommonAccord/Cmacc-Org/blob/master/Doc/G/NVCA/2020/Indemn/Form/0.md)
- [NVCA/2020/Share/Sec](https://github.com/CommonAccord/Cmacc-Org/tree/master/Doc/G/NVCA/2020/Share/Sec): shared Notice, Dispute, Assign and Waive sections
- [G/Z/Base](https://github.com/CommonAccord/Cmacc-Org/blob/master/Doc/G/Z/Base): how `Ti`, `sec`, `Sec` and `xlist` combine
