<<dd_version: 2>>
<<dd_include: stata-markdown-headers.txt >>

# 2025 NTIA Internet Use Survey: Getting Started
National Telecommunications and Information Administration
2026-12-8

## Introduction

The NTIA Internet Use Survey includes questions about computer and Internet use by households as a whole as well as individuals within sampled households. As a result, it is possible to calculate estimates for either households or individuals (see [tech-docs/README.md](https://github.com/NTIADC/ntia-internet-use-survey/blob/main/tech-docs/README.md) for details). For this demonstration, we will be producing some basic estimates at the individual level. Before getting started, ensure you have a recent version of [Stata](https://www.stata.com/) installed. We also have [another version of this walk-through](2025-getting-started-r.html) written for [R](https://www.r-project.org/).

Before getting started, obtain the DTA versions of the NTIA Internet Use Survey datasets you'd like to use from [NTIA's dataset downlod page](https://ntia.gov/page/download-ntia-internet-use-survey-datasets). To follow this guide, you will need the DTA-format datasets for 2017, 2019, 2021, 2023, and 2025, as well as the file called "ntia-analyze-table." We will assume that all needed datasets are stored in your current working directory.

## Internet Use in 2025

How widespread was Internet use in 2025? To find out, let's recode the variables for Internet use at various locations into an overall indicator (see Attachment 7 of [the Census Bureau's technical document](https://github.com/NTIADC/ntia-internet-use-survey/blob/main/tech-docs/november-2025-techdocs.pdf) for a full variable listing), and use the built-in `svy` commands to perform weighted calculations that account for the survey design when estimating variance:

~~~~
<<dd_do>>
frame create nov25
frame nov25 {
	use nov25-cps
	// Create a variable for overall Internet use by combining the combining the locations asked about in the survey.
	// We exclude observations for persons under the age of 3 (prtage < 3) and those who are active duty military (prpertyp == 3) as they are not in the sample.
	generate internetUser = (peinhome == 1 | peinwork == 1 | peinschl == 1 | peincafe == 1 | peintrav == 1 | peinlico == 1 | peinelho == 1 | peinothr == 1) if prtage >= 3 & prpertyp != 3
	frame put if prtage >= 3 & prpertyp != 3, into(nov25Per) // Create a new frame containing just the 3+ civilian population.
}
frame nov25Per {
	svyset [iw=pwsswgt], sdrweight(pewgt1-pewgt160) vce(sdr) mse // Set survey design for the frame.
	// Use svy-prefixed commands to calculate the proportion and total number of Internet users in 2025.
	svy, double: mean internetUser
	local netProp = r(table)["b", "internetUser"] // Saves point estimate for easy display in the text below.
	svy, double: total internetUser, cformat(%9.0f)
	local netTotal = r(table)["b", "internetUser"]
}
<</dd_do>>
~~~~

The data show that **<<dd_display: round(`netProp' * 100)>> percent** of Americans ages 3 and older used the Internet in 2025, which corresponds to approximately **<<dd_display: round(`netTotal' / 1000000)>> million people**. Note that the coding of internetUser was conditional on each observation belonging to a person who is at least three years old (as recorded in variable `prtage`) and is not currently an active duty member of the military (represented by a `prpertyp` value of 3). The Census Bureau only gathers computer and Internet use data for civilians who are at least 3 years old.

An important feature of Stata's `svy` suite of commands is the ability to specify survey design information for the dataset being analyzed, including the appropriate weighting and variance estimation details. You can use the `svyset` command to specify survey design information for a particular data frame, including to make use of replicate weights for variance estimation, as is the case for the NTIA Internet Use Survey and its parent data collection, the Current Population Survey (see [documentation](https://github.com/NTIADC/ntia-internet-use-survey/tree/main/tech-docs#accurately-estimating-variance) for more details). Because we are performing person-level analysis, we create a subset of the full dataset that includes observations for age 3+ civilians, and then use `svyset` to specify the standard weighting variable used for estimating persons (`pwsswgt`) and the corresponding set of replicate weights (`pewgt1` through `pewgt160`).

One the survey design has been specified, we can use estimation commands with the `svy:` prefix (in this case also including the `double` option to ensure double-precision calculations) without needing to re-specify all the details each time.

## Internet Use Over Time

The NTIA Internet Use Survey has been fielded 18 times over the past three decades, so a particular strength of this data collection is in its lengthy time series. While data users may well find themselves needing to repeat calculations across multiple datasets, NTIA also makes available a [CSV file](https://ntia.gov/sites/default/files/data_central_downloads/datasets/ntia-analyze-table.csv) containing thousands of estimates for dozens of metrics that NTIA has tracked over time, including for different populations of interest and broken out by state and various demographics. This file is known as the [Analyze Table](https://ntia.gov/sites/default/files/data_central_downloads/datasets/ntia-analyze-table.csv) and can be found on the [dataset downlod page](https://ntia.gov/page/download-ntia-internet-use-survey-datasets). The main purpose of the Analyze Table is to provide all the estimates used by [NTIA's Data Explorer tool](https://www.ntia.gov/data/explorer), but it can also serve as a useful shortcut if you're interested in estimates that NTIA has already calculated.

For example, we can use the Analyze Table to quickly see how Internet use has grown since the late 1990s:

~~~~
<<dd_do>>
frame create tableNetUser
frame tableNetUser {
	// The Analyze Table contains estimates for many variables, often for multiple universes.
	// We just want national estimates for internetUser among all age 3+ persons.
	use ntia-analyze-table if variable == "internetUser" & universe == "isPerson"
	keep dataset usProp usPropSE
	list *, clean noobs
	generate upperCI = usProp + (usPropSE * 1.96)
	generate lowerCI = usProp - (usPropSE * 1.96)
	twoway rarea upperCI lowerCI dataset, color(pink) || line usProp dataset, color(blue) title("Internet Use in the US, Percent of Age 3+ Persons, 1998–2025") legend(off) ylabel(.2 "20%" .4 "40%" .6 "60%" .8 "80%") xtitle("") xlabel(,format(%tdCCYY))
}
<</dd_do>>
~~~~
<<dd_graph: saving(stata-fig1.svg) replace>>

<<dd_do: quietly>>
frame change tableNetUser // need set active frame for dd_display commands to work in next paragraph
<</dd_do>>
There are hundreds of rows and columns in the Analyze Table, so we narrowed the data frame to just the relevant subset: rows where the variable name is "internetUser" and the universe of interest is "isPerson" (which indicates the estimate is for all age 3+ civilian persons), and only the columns named `dataset` (the month and year of the survey), `usProp` (the estimated proportion for the entire United States), and `usPropSE` (the standard error of that estimate). We then calculated the upper and lower bounds of the 95% confidence interval, and plotted the estimates on a chart with pink shading showing the confidence interval. Internet use grew from **<<dd_display: round(usProp[1] * 100)>> percent** of Americans in <<dd_display: %tdCCYY dataset[1]>> to **<<dd_display: round(usProp[_N] * 100)>> percent** in <<dd_display: %tdCCYY dataset[_N]>>. Note that, thanks to the NTIA Internet Use Survey's large sample size, margins of error are quite small at the national level. For example, at the 95% confidence level, we expect Internet use in 2025 to be within +/-<<dd_display: %2.1f round(usPropSE[_N] * 196, .1)>> percentage points of the survey estimate. Variance does increase when looking at subsets of the total population, such as individual states or demographic groups, so we always advise watching the error terms.

## Fixed and Mobile Internet Services

Clicking around the [Data Explorer](https://www.ntia.gov/data/explorer) tool shows just how extensive the Analyze Table is, but even that only scratches the surface of what's possible using the full NTIA Internet Use Survey datasets. For example, we gather data on what types of Internet access services are used in households, including mobile data plans, wired technologies like cable, fiber, and DSL, satellite Internet services, and (as of 2025) fixed wireless services. One of many potentially interesting uses of these data is to look at what proportion of Americans live in households that have both mobile and fixed Internet services, broken out by income. To observe this over time, we add datasets going back to 2017, code new variables in each dataset indicating presence of both fixed and mobile services in the household and consolidating the income ranges specified in `hefaminc`, and then calculate the estimates in each dataset and record them in a data frame of results:

~~~~
<<dd_do>>
frame create ispStatusIncome dataset incU25 incU25LowerCI incU25UpperCI inc2549 inc2549LowerCI inc2549UpperCI inc5074 inc5074LowerCI inc5074UpperCI inc7599 inc7599LowerCI inc7599UpperCI inc100 inc100LowerCI inc100UpperCI // we will post results from each dataset here
foreach d in nov17 nov19 nov21 nov23 { // nov25 is already loaded so we don't need to create a data frame for it
	frame create `d'
	frame `d': use `d'-cps
}
frame drop nov25Per // will be recreating nov25Per frame after adding more variables
foreach d in nov17 nov19 nov21 nov23 nov25 {
	// Iterate over each dataset to:
	//    1) create income and ISP status variables,
	//    2) calculate the proportion of persons in households with both fixed and mobile Internet services by income, and
	//    3) post the results in a frame called ispStatusIncome.
	frame `d' {
		// income recode is the same across 2017-2025 datasets, and ISP Status only changes in 2023 (removed dial-up option) and 2025 (added fixed wireless)
		recode hefaminc (-1 = .) (1/7 = 0 "< $25K") (8/11 = 1 "$25K-49,999") (12/13 = 2 "$50K-74,999") (14 = 3 "$75K-99,999") (15/16 = 4 "$100K +"), gen(income)
		if (hryear4[1] >= 2017 & hryear4[1] <= 2021) {
			generate fixedAndMobile = (hemobdat == 1 & (hehomte1 == 1 | hehomte2 == 1 | hehomte4 == 1)) if prtage >= 3 & prpertyp != 3
		}
		else if (hryear4[1] == 2023) {
			generate fixedAndMobile = (hemobdat == 1 & (hehomte1 == 1 | hehomte2 == 1 | hehomte3 == 1)) if prtage >= 3 & prpertyp != 3
		}
		else if (hryear4[1] == 2025) {
			generate fixedAndMobile = (hemobdat == 1 & (hehomte1 == 1 | hehomte2 == 1 | hehomte3 == 1 | hehomte4 == 1)) if prtage >= 3 & prpertyp != 3
		}
		frame put if prtage >= 3 & prpertyp != 3, into(`d'Per)
	}
	frame `d'Per {
		svyset [iw=pwsswgt], sdrweight(pewgt1-pewgt160) vce(sdr) mse
		svy, double: mean fixedAndMobile, over(income)
		frame post ispStatusIncome (mdy(hrmonth[1], 1, hryear4[1])) (r(table)["b", 1]) (r(table)["ll", 1]) (r(table)["ul", 1]) (r(table)["b", 2]) (r(table)["ll", 2]) (r(table)["ul", 2]) (r(table)["b", 3]) (r(table)["ll", 3]) (r(table)["ul", 3]) (r(table)["b", 4]) (r(table)["ll", 4]) (r(table)["ul", 4]) (r(table)["b", 5]) (r(table)["ll", 5]) (r(table)["ul", 5])
	}
}
// Show the national proportions of persons in households with both fixed and mobile Internet services for 2017 and 2025.
frame nov25Per: svy, double: mean fixedAndMobile
local fixedMobile25 = r(table)["b", "fixedAndMobile"]
frame nov17Per: svy, double: mean fixedAndMobile
local fixedMobile17 = r(table)["b", "fixedAndMobile"]
// Prepare the graph of fixed + mobile by income over time.
frame ispStatusIncome {
	local groups U25 2549 5074 7599 100
	local colors navy maroon forest_green dkorange teal
	local areas
	local lines
	local i = 0
	foreach g of local groups {
		local ++i
		local c : word `i' of `colors'
		local areas `areas' (rarea inc`g'UpperCI inc`g'LowerCI dataset, color(`c'%20) lwidth(none))
		local lines `lines' (line inc`g' dataset, lcolor(`c'))
	}
	twoway `areas' `lines', ///
		title("Fixed + Mobile Internet in Household by Family Income" "Percent of Age 3+ Persons, 2017–2025") ///
		xtitle("") ///
		xlabel(`=td(1jan2017)' `=td(1jan2020)' `=td(1jan2023)' `=td(1jan2026)', format(%tdCCYY)) ///
		ylabel(.4 "40%" .5 "50%" .6 "60%" .7 "70%" .8 "80%") ///
		legend(order(6 "<$25K" 7 "$25K-49,999" 8 "$50K-74,999" 9 "$75K-99,999" 10 "$100K+") ///
			cols(2) region(fcolor(none) lstyle(none)) ring(0) bplacement(seast))
}
<</dd_do>>
~~~~
<<dd_graph: saving(stata-fig2.svg) replace>>

Overall, **<<dd_display: round(`fixedMobile25' * 100)>> percent** of the population lived in a household with both fixed and mobile Internet services in 2025--a **<<dd_display: round((`fixedMobile25' - `fixedMobile17') * 100)>> percentage point** increase since 2017. Throughout this period, those in higher-income households were more likely to have more types of services, though the gap has been narrowing.

We will continue posting more sample code on [the NTIA Internet Use Survey's GitHub repository](https://github.com/NTIADC/ntia-internet-use-survey), including future walk-throughs focused on household-level data, as well as the online activities questions (which are individual-level but only went to a randomly-selected Internet user in each household, necessitating the use of special weights). In the meantime, please don't hesitate to email [data@ntia.gov](mailto:data@ntia.gov) with any questions.
