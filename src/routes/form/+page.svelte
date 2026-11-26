<script lang="ts">
    import { goto } from "$app/navigation";
    import { getToken, selectedLanguage } from "$lib/stores/user";
    import type { Language } from "$lib/types";

    type QuestionOption = { value: string | number; label: string };
    type QuestionType = "number" | "text" | "textarea" | "radio" | "checkboxes" | "choice" | "scale";

    type Question = {
        id: string;
        label: string;
        type: QuestionType;
        optional?: boolean;
        options?: QuestionOption[];
        // numeric endpoints for "scale" questions
        min?: number;
        max?: number;
        lowLabel?: string;
        highLabel?: string;
        placeholder?: string;
        // only render when another answer matches (e.g. "if yes" follow-ups)
        showIf?: { id: string; value: string | number };
    };

    type Section = {
        id: string;
        title: string;
        description?: string;
        questions: Question[];
        // when present, each question is rendered as a row answered with these columns
        matrixColumns?: QuestionOption[];
    };

    type QuestionnaireContent = {
        title: string;
        subtitle: string;
        optional: string;
        submit: string;
        sections: Section[];
    };

    type Answer = string | number | string[] | undefined;

    const opt = (value: string | number, label: string): QuestionOption => ({ value, label });
    const yesNo = (yes: string, no: string): QuestionOption[] => [opt("yes", yes), opt("no", no)];
    const who5 = (labels: string[]): QuestionOption[] => [5, 4, 3, 2, 1, 0].map((value, i) => opt(value, labels[i] ?? ""));

    const content: Record<Language, QuestionnaireContent> = {
        english: {
            title: "Air Quality Questionnaire",
            subtitle: "Thank you for taking the time to answer the following questions.",
            optional: "optional",
            submit: "Submit",
            sections: [
                {
                    id: "demographics",
                    title: "Demographics",
                    description: "These questions are asked only at the beginning.",
                    questions: [
                        { id: "age", label: "Age", type: "number" },
                        {
                            id: "gender",
                            label: "Gender",
                            type: "radio",
                            options: [opt("female", "Female"), opt("male", "Male"), opt("prefer_not_to_say", "Prefer not to say")],
                        },
                        {
                            id: "municipality",
                            label: "Which coastal municipality do you live in?",
                            type: "radio",
                            options: [opt("izola", "Izola"), opt("koper", "Koper"), opt("piran", "Piran"), opt("ankaran", "Ankaran")],
                        },
                        { id: "adults", label: "Number of adults in your household", type: "number" },
                        { id: "children", label: "Number of children in your household", type: "number" },
                        {
                            id: "sensor_room",
                            label: "In which room is the sensor placed?",
                            type: "radio",
                            options: [opt("living_room", "Living room"), opt("bedroom", "Bedroom"), opt("dining_room", "Dining room"), opt("home_office", "Home office"), opt("other", "Other")],
                        },
                        {
                            id: "sensor_room_other",
                            label: "Other room",
                            type: "text",
                            placeholder: "Please specify",
                            optional: true,
                            showIf: { id: "sensor_room", value: "other" },
                        },
                        {
                            id: "hours_home",
                            label: "How many hours per day do you usually spend at home?",
                            type: "radio",
                            options: [opt("lt4", "Less than 4 hours"), opt("4to8", "4 to 8 hours"), opt("8to12", "8 to 12 hours"), opt("gt12", "More than 12 hours")],
                        },
                        {
                            id: "smoking",
                            label: "Do you smoke in your home? (cigarettes, e-cigarettes, vape)",
                            type: "radio",
                            options: yesNo("Yes", "No"),
                        },
                    ],
                },
                {
                    id: "home",
                    title: "Home details",
                    questions: [
                        {
                            id: "dwelling_type",
                            label: "In what type of housing unit do you live?",
                            type: "radio",
                            options: [opt("detached", "Detached house"), opt("semi_detached", "Semi-detached / duplex"), opt("terraced", "Terraced house"), opt("apartment", "Apartment building")],
                        },
                        { id: "heating", label: "Do you have a heating system?", type: "radio", options: yesNo("Yes", "No") },
                        { id: "cooling", label: "Do you have a cooling system?", type: "radio", options: yesNo("Yes", "No") },
                        {
                            id: "mechanical_ventilation",
                            label: "Do you have mechanical ventilation / a ventilation system?",
                            type: "radio",
                            options: yesNo("Yes", "No"),
                        },
                        {
                            id: "materials",
                            label: "Which materials predominate in your home (furniture, wall coverings, etc.)?",
                            type: "checkboxes",
                            options: [opt("stone_concrete", "Stone, concrete"), opt("wood", "Wood"), opt("imitation_wood", "Imitation wood"), opt("natural_fibers", "Natural fibers (cotton, linen, hemp)"), opt("synthetic_fibers", "Synthetic fibers (polyester, polyamide, acrylic, etc.)")],
                        },
                    ],
                },
                {
                    id: "air_quality",
                    title: "Air quality questions",
                    questions: [
                        {
                            id: "concern_before",
                            label: "Were you concerned about the air quality in your home before taking part in this research?",
                            type: "radio",
                            options: yesNo("Yes", "No"),
                        },
                        {
                            id: "knowledge_level",
                            label: "How much do you currently know about indoor air quality?",
                            type: "choice",
                            options: [opt(1, "Nothing (1)"), opt(2, "A little (2)"), opt(3, "A lot (3)")],
                        },
                        {
                            id: "behavior_change",
                            label: "Do you think the presence of an air quality sensor has changed or will change your behavior?",
                            type: "radio",
                            options: yesNo("Yes", "No"),
                        },
                        {
                            id: "behavior_change_notes",
                            label: "If yes, in what way?",
                            type: "textarea",
                            optional: true,
                            showIf: { id: "behavior_change", value: "yes" },
                        },
                    ],
                },
                {
                    id: "who5",
                    title: "Well-being (WHO-5)",
                    description: "Please answer how you have felt over the last two weeks.",
                    matrixColumns: who5(["All of the time", "Most of the time", "More than half of the time", "Less than half of the time", "Some of the time", "At no time"]),
                    questions: [
                        { id: "who5_cheerful", label: "I have felt cheerful and in good spirits.", type: "choice" },
                        { id: "who5_calm", label: "I have felt calm and relaxed.", type: "choice" },
                        { id: "who5_active", label: "I have felt active and vigorous.", type: "choice" },
                        { id: "who5_rested", label: "I woke up feeling fresh and rested.", type: "choice" },
                        { id: "who5_interested", label: "My daily life has been filled with things that interest me.", type: "choice" },
                    ],
                },
                {
                    id: "thermal",
                    title: "Thermal comfort",
                    questions: [
                        {
                            id: "thermal_sensation",
                            label: "How do you feel right now?",
                            type: "choice",
                            options: [opt(-3, "Cold (-3)"), opt(-2, "Cool (-2)"), opt(-1, "Slightly cool (-1)"), opt(0, "Neutral (0)"), opt(1, "Slightly warm (1)"), opt(2, "Warm (2)"), opt(3, "Hot (3)")],
                        },
                        {
                            id: "thermal_comfort",
                            label: "How comfortable do you feel right now?",
                            type: "choice",
                            options: [opt(0, "Comfortable (0)"), opt(1, "Slightly uncomfortable (1)"), opt(2, "Uncomfortable (2)"), opt(3, "Very uncomfortable (3)")],
                        },
                    ],
                },
                {
                    id: "ieq",
                    title: "Indoor environmental quality",
                    questions: [
                        {
                            id: "ieq_temperature",
                            label: "How would you describe the temperature in your living space?",
                            type: "scale",
                            lowLabel: "Uncomfortable (1)",
                            highLabel: "Comfortable (7)",
                        },
                        {
                            id: "ieq_air_quality",
                            label: "How would you describe the air quality in your home?",
                            type: "scale",
                            lowLabel: "Unsatisfactory (1)",
                            highLabel: "Satisfactory (7)",
                        },
                        {
                            id: "ieq_noise",
                            label: "How would you describe the noise in your home in general?",
                            type: "scale",
                            lowLabel: "Unsatisfactory (1)",
                            highLabel: "Satisfactory (7)",
                        },
                        {
                            id: "ieq_lighting",
                            label: "How would you describe the quality of general lighting in your home?",
                            type: "scale",
                            lowLabel: "Unsatisfactory (1)",
                            highLabel: "Satisfactory (7)",
                        },
                        {
                            id: "ieq_comfort",
                            label: "How would you rate the overall comfort in your home?",
                            type: "scale",
                            lowLabel: "Unsatisfactory (1)",
                            highLabel: "Satisfactory (7)",
                        },
                    ],
                },
                {
                    id: "general",
                    title: "General question",
                    questions: [
                        {
                            id: "air_quality_vs_last_month",
                            label: "How would you rate the air quality in your home compared to last month?",
                            type: "choice",
                            options: [opt(1, "Much better (1)"), opt(2, "Better (2)"), opt(3, "The same (3)"), opt(4, "Worse (4)"), opt(5, "Much worse (5)")],
                        },
                    ],
                },
                {
                    id: "sensor",
                    title: "Sensor questions",
                    questions: [
                        {
                            id: "checked_measurements",
                            label: "Have you checked the air quality measurements in the last month?",
                            type: "radio",
                            options: yesNo("Yes", "No"),
                        },
                        {
                            id: "sensor_influenced_behavior",
                            label: "Do you think the presence of the sensor or its measurements has influenced your behavior?",
                            type: "radio",
                            options: yesNo("Yes", "No"),
                        },
                        {
                            id: "sensor_influence_notes",
                            label: "If yes, how?",
                            type: "textarea",
                            optional: true,
                            showIf: { id: "sensor_influenced_behavior", value: "yes" },
                        },
                        {
                            id: "sensor_increased_concern",
                            label: "Have the sensor measurements made you more concerned about the air quality in your home?",
                            type: "radio",
                            options: yesNo("Yes", "No"),
                        },
                        {
                            id: "other_comments",
                            label: "Would you like to report anything else regarding your living environment?",
                            type: "textarea",
                            optional: true,
                        },
                    ],
                },
            ],
        },
        slovenian: {
            title: "Anketa o kakovosti zraka",
            subtitle: "Hvala, da si vzamete čas za odgovore na naslednja vprašanja.",
            optional: "neobvezno",
            submit: "Pošlji",
            sections: [
                {
                    id: "demographics",
                    title: "Demografski podatki",
                    description: "Vprašanja, ki bodo postavljena samo na začetku.",
                    questions: [
                        { id: "age", label: "Starost", type: "number" },
                        {
                            id: "gender",
                            label: "Spol",
                            type: "radio",
                            options: [opt("female", "Ž"), opt("male", "M"), opt("prefer_not_to_say", "Ne želim deliti")],
                        },
                        {
                            id: "municipality",
                            label: "V kateri od obalnih občin prebivate?",
                            type: "radio",
                            options: [opt("izola", "Izola"), opt("koper", "Koper"), opt("piran", "Piran"), opt("ankaran", "Ankaran")],
                        },
                        { id: "adults", label: "Število odraslih v gospodinjstvu", type: "number" },
                        { id: "children", label: "Število otrok v gospodinjstvu", type: "number" },
                        {
                            id: "sensor_room",
                            label: "V kateri sobi imate postavljen senzor?",
                            type: "radio",
                            options: [opt("living_room", "Dnevna soba"), opt("bedroom", "Spalnica"), opt("dining_room", "Jedilnica"), opt("home_office", "Domača pisarna"), opt("other", "Drugo")],
                        },
                        {
                            id: "sensor_room_other",
                            label: "Druga soba",
                            type: "text",
                            placeholder: "Navedite",
                            optional: true,
                            showIf: { id: "sensor_room", value: "other" },
                        },
                        {
                            id: "hours_home",
                            label: "Koliko ur na dan navadno preživite doma?",
                            type: "radio",
                            options: [opt("lt4", "Manj kot 4 ure"), opt("4to8", "4 do 8 ur"), opt("8to12", "8 do 12 ur"), opt("gt12", "Več kot 12 ur")],
                        },
                        {
                            id: "smoking",
                            label: "Ali kadite v svojem domu? (cigarete, elektronske cigarete, vape)",
                            type: "radio",
                            options: yesNo("Da", "Ne"),
                        },
                    ],
                },
                {
                    id: "home",
                    title: "Podatki o domu",
                    questions: [
                        {
                            id: "dwelling_type",
                            label: "V kakšni stanovanjski enoti živite?",
                            type: "radio",
                            options: [opt("detached", "Samostojna hiša"), opt("semi_detached", "Dvojček / duplex"), opt("terraced", "Vrstna hiša"), opt("apartment", "Večstanovanjska hiša / blok")],
                        },
                        { id: "heating", label: "Ali imate ogrevalni sistem?", type: "radio", options: yesNo("Da", "Ne") },
                        { id: "cooling", label: "Ali imate sistem za hlajenje?", type: "radio", options: yesNo("Da", "Ne") },
                        {
                            id: "mechanical_ventilation",
                            label: "Ali imate mehansko prezračevanje / prezračevalni sistem?",
                            type: "radio",
                            options: yesNo("Da", "Ne"),
                        },
                        {
                            id: "materials",
                            label: "Kateri materiali prevladujejo v vašem domu (pohištvo, stenske obloge itd.)?",
                            type: "checkboxes",
                            options: [opt("stone_concrete", "Kamen, beton"), opt("wood", "Les"), opt("imitation_wood", "Imitacija lesa"), opt("natural_fibers", "Naravna vlakna (bombaž, lan, konoplja)"), opt("synthetic_fibers", "Sintetična vlakna (poliester, poliamid, akril itd.)")],
                        },
                    ],
                },
                {
                    id: "air_quality",
                    title: "Vprašanja o kakovosti zraka",
                    questions: [
                        {
                            id: "concern_before",
                            label: "Ali ste bili zaskrbljeni glede kakovosti zraka v vašem domu, preden ste se udeležili te raziskave?",
                            type: "radio",
                            options: yesNo("Da", "Ne"),
                        },
                        {
                            id: "knowledge_level",
                            label: "Koliko trenutno veste o kakovosti zraka v zaprtih prostorih?",
                            type: "choice",
                            options: [opt(1, "Nič (1)"), opt(2, "Malo (2)"), opt(3, "Veliko (3)")],
                        },
                        {
                            id: "behavior_change",
                            label: "Menite, da je prisotnost senzorja za kakovost zraka spremenila ali bo spremenila vaše vedenje?",
                            type: "radio",
                            options: yesNo("Da", "Ne"),
                        },
                        {
                            id: "behavior_change_notes",
                            label: "Če da, v kakšnem smislu?",
                            type: "textarea",
                            optional: true,
                            showIf: { id: "behavior_change", value: "yes" },
                        },
                    ],
                },
                {
                    id: "who5",
                    title: "Počutje (WHO-5)",
                    description: "Prosimo, odgovorite, kako ste se počutili v zadnjih dveh tednih.",
                    matrixColumns: who5(["Ves čas", "Večino časa", "Več kot polovico časa", "Manj kot polovico časa", "Včasih", "Nikoli"]),
                    questions: [
                        { id: "who5_cheerful", label: "Počutil sem se veselo in v dobrem razpoloženju.", type: "choice" },
                        { id: "who5_calm", label: "Počutil sem se mirno in sproščeno.", type: "choice" },
                        { id: "who5_active", label: "Počutil sem se aktiven in poln energije.", type: "choice" },
                        { id: "who5_rested", label: "Zbudil sem se svež in spočit.", type: "choice" },
                        { id: "who5_interested", label: "Moje vsakdanje življenje je polno stvari, ki me zanimajo.", type: "choice" },
                    ],
                },
                {
                    id: "thermal",
                    title: "Toplotno udobje",
                    questions: [
                        {
                            id: "thermal_sensation",
                            label: "Kako se trenutno počutite?",
                            type: "choice",
                            options: [opt(-3, "Mrzlo (-3)"), opt(-2, "Hladno (-2)"), opt(-1, "Rahlo hladno (-1)"), opt(0, "Nevtralno (0)"), opt(1, "Rahlo toplo (1)"), opt(2, "Toplo (2)"), opt(3, "Vroče (3)")],
                        },
                        {
                            id: "thermal_comfort",
                            label: "Kako udobno se trenutno počutite?",
                            type: "choice",
                            options: [opt(0, "Udobno (0)"), opt(1, "Rahlo neudobno (1)"), opt(2, "Neudobno (2)"), opt(3, "Zelo neudobno (3)")],
                        },
                    ],
                },
                {
                    id: "ieq",
                    title: "Kakovost notranjega okolja",
                    questions: [
                        {
                            id: "ieq_temperature",
                            label: "Kako bi opisali temperaturo v vašem bivalnem prostoru?",
                            type: "scale",
                            lowLabel: "Neudobna (1)",
                            highLabel: "Udobna (7)",
                        },
                        {
                            id: "ieq_air_quality",
                            label: "Kako bi opisali kakovost zraka v vašem domu?",
                            type: "scale",
                            lowLabel: "Nezadovoljiva (1)",
                            highLabel: "Zadovoljiva (7)",
                        },
                        {
                            id: "ieq_noise",
                            label: "Kako bi na splošno opisali hrup v vašem domu?",
                            type: "scale",
                            lowLabel: "Nezadovoljiva (1)",
                            highLabel: "Zadovoljiva (7)",
                        },
                        {
                            id: "ieq_lighting",
                            label: "Kako bi opisali kakovost splošne osvetlitve v vašem domu?",
                            type: "scale",
                            lowLabel: "Nezadovoljiva (1)",
                            highLabel: "Zadovoljiva (7)",
                        },
                        {
                            id: "ieq_comfort",
                            label: "Kako bi ocenili splošno udobje v svojem domu?",
                            type: "scale",
                            lowLabel: "Nezadovoljivo (1)",
                            highLabel: "Zadovoljivo (7)",
                        },
                    ],
                },
                {
                    id: "general",
                    title: "Splošno vprašanje",
                    questions: [
                        {
                            id: "air_quality_vs_last_month",
                            label: "Kako bi ocenili kakovost zraka v svojem domu v primerjavi s prejšnjim mesecem?",
                            type: "choice",
                            options: [opt(1, "Precej boljša (1)"), opt(2, "Boljša (2)"), opt(3, "Enaka (3)"), opt(4, "Slabša (4)"), opt(5, "Precej slabša (5)")],
                        },
                    ],
                },
                {
                    id: "sensor",
                    title: "Vprašanja v zvezi s senzorjem",
                    questions: [
                        {
                            id: "checked_measurements",
                            label: "Ali ste v zadnjem mesecu preverili meritve kakovosti zraka?",
                            type: "radio",
                            options: yesNo("Da", "Ne"),
                        },
                        {
                            id: "sensor_influenced_behavior",
                            label: "Ali menite, da je prisotnost senzorja oz. njegove meritve vplivala na vaše ravnanje?",
                            type: "radio",
                            options: yesNo("Da", "Ne"),
                        },
                        {
                            id: "sensor_influence_notes",
                            label: "Če da, kako?",
                            type: "textarea",
                            optional: true,
                            showIf: { id: "sensor_influenced_behavior", value: "yes" },
                        },
                        {
                            id: "sensor_increased_concern",
                            label: "Ali so vas meritve senzorja spodbudile k večji zaskrbljenosti glede kakovosti zraka v vašem domu?",
                            type: "radio",
                            options: yesNo("Da", "Ne"),
                        },
                        {
                            id: "other_comments",
                            label: "Ali bi radi poročali še o čem drugem v zvezi z vašim bivalnim okoljem?",
                            type: "textarea",
                            optional: true,
                        },
                    ],
                },
            ],
        },
    };

    // undefined falls back to english
    const t = $derived(content[$selectedLanguage ?? "english"]);

    // Single flat object holding every answer as a `questionId: response` pair.
    const initialResponse: Record<string, Answer> = {};
    for (const section of content.english.sections) {
        for (const question of section.questions) {
            initialResponse[question.id] = undefined;
        }
    }

    let response = $state<Record<string, Answer>>(initialResponse);
    let submitting = $state(false);

    // TODO: confirm the questionnaire submission endpoint with the backend team.
    const SUBMIT_URL = "";

    function textValue(id: string): string {
        const value = response[id];
        return value === undefined || Array.isArray(value) ? "" : String(value);
    }

    function setText(id: string, value: string) {
        response[id] = value === "" ? undefined : value;
    }

    function setNumber(id: string, value: string) {
        response[id] = value === "" ? undefined : Number(value);
    }

    function isChecked(question: Question, value: string | number): boolean {
        const current = response[question.id];
        return Array.isArray(current) && current.includes(String(value));
    }

    function toggleOption(question: Question, value: string | number, checked: boolean) {
        const current = response[question.id];
        const list = Array.isArray(current) ? [...current] : [];
        const index = list.indexOf(String(value));
        if (checked && index === -1) list.push(String(value));
        if (!checked && index !== -1) list.splice(index, 1);
        response[question.id] = list;
    }

    function scaleValues(question: Question): number[] {
        const min = question.min ?? 1;
        const max = question.max ?? 7;
        return Array.from({ length: max - min + 1 }, (_, i) => min + i);
    }

    // Builds the JSON payload as `English question: chosen response` pairs.
    function buildSubmission(): Record<string, string | number | string[]> {
        const payload: Record<string, string | number | string[]> = {};

        for (const section of content.english.sections) {
            for (const question of section.questions) {
                // skip follow-ups that are not currently shown
                if (question.showIf && response[question.showIf.id] !== question.showIf.value) continue;

                const answer = response[question.id];
                if (answer === undefined || (Array.isArray(answer) && answer.length === 0)) continue;

                const options = section.matrixColumns ?? question.options;
                payload[question.label] = toSubmitValue(answer, options);
            }
        }

        return payload;
    }

    // Maps the stored answer back to the label of the option that was chosen.
    function toSubmitValue(answer: Exclude<Answer, undefined>, options?: QuestionOption[]): string | number | string[] {
        if (Array.isArray(answer)) {
            return answer.map((value) => optionLabel(options, value) ?? String(value));
        }
        return optionLabel(options, answer) ?? answer;
    }

    function optionLabel(options: QuestionOption[] | undefined, value: string | number): string | undefined {
        return options?.find((option) => option.value === value)?.label;
    }

    async function handleSubmit() {
        const payload = buildSubmission();
        submitting = true;

        console.log(payload);
        try {
            const res = await fetch("https://data.iaq.innorenew.eu/citizens_science/survey.php", {
                method: "POST",
                headers: { "Content-Type": "application/json" },
                body: JSON.stringify({ device: getToken(), responses: payload }),
            });
            if (!res.ok) throw new Error(`Submission failed: ${res.status}`);
            alert("Hvala");
            await goto("/");
        } catch (error) {
            console.error("Form submission failed", error);
        } finally {
            submitting = false;
        }
    }
</script>

<div class="px-4 py-8">
    <form
        class="mx-auto max-w-3xl space-y-8 pb-10"
        onsubmit={(e) => {
            e.preventDefault();
            handleSubmit();
        }}
    >
        <header class="space-y-2">
            <h1 class="text-4xl font-bold text-gray-900">{t.title}</h1>
            <p class="text-sm text-gray-500">{t.subtitle}</p>
        </header>

        {#each t.sections as section (section.id)}
            <section class="space-y-6 rounded-2xl border border-gray-200 bg-stone-50 p-6">
                <div class="space-y-6">
                    {#each section.questions as question (question.id)}
                        {#if !question.showIf || response[question.showIf.id] === question.showIf.value}
                            <div class="space-y-2">
                                <div class="font-medium text-gray-800">
                                    {question.label}
                                    {#if question.optional}
                                        <span class="text-xs font-normal text-gray-400">({t.optional})</span>
                                    {/if}
                                </div>

                                {#if section.matrixColumns || question.type === "choice"}
                                    <div class="flex flex-wrap gap-2">
                                        {#each section.matrixColumns ?? question.options ?? [] as option (option.value)}
                                            {@const isSelected = response[question.id] === option.value}
                                            <button
                                                type="button"
                                                onclick={() => {
                                                    response[question.id] = option.value;
                                                }}
                                                class="rounded-xl border px-3 py-2 text-sm transition {isSelected ? 'border-indigo-500 bg-indigo-500 text-white shadow-sm' : 'border-gray-200 bg-white text-gray-700 hover:border-indigo-300'}"
                                            >
                                                {option.label}
                                            </button>
                                        {/each}
                                    </div>
                                {:else if question.type === "radio"}
                                    <div class="space-y-2">
                                        {#each question.options ?? [] as option (option.value)}
                                            <label class="flex cursor-pointer items-center gap-3">
                                                <input
                                                    type="radio"
                                                    name={question.id}
                                                    value={option.value}
                                                    checked={response[question.id] === option.value}
                                                    onchange={() => {
                                                        response[question.id] = option.value;
                                                    }}
                                                    class="size-4 accent-indigo-500"
                                                />
                                                <span class="text-gray-700">{option.label}</span>
                                            </label>
                                        {/each}
                                    </div>
                                {:else if question.type === "checkboxes"}
                                    <div class="space-y-2">
                                        {#each question.options ?? [] as option (option.value)}
                                            <label class="flex cursor-pointer items-center gap-3">
                                                <input type="checkbox" checked={isChecked(question, option.value)} onchange={(e) => toggleOption(question, option.value, e.currentTarget.checked)} class="size-4 accent-indigo-500" />
                                                <span class="text-gray-700">{option.label}</span>
                                            </label>
                                        {/each}
                                    </div>
                                {:else if question.type === "scale"}
                                    <div class="space-y-2">
                                        <div class="flex flex-wrap gap-2">
                                            {#each scaleValues(question) as value (value)}
                                                {@const isSelected = response[question.id] === value}
                                                <button
                                                    type="button"
                                                    onclick={() => {
                                                        response[question.id] = value;
                                                    }}
                                                    class="size-10 rounded-xl border text-sm font-medium transition {isSelected ? 'border-indigo-500 bg-indigo-500 text-white shadow-sm' : 'border-gray-200 bg-white text-gray-700 hover:border-indigo-300'}"
                                                >
                                                    {value}
                                                </button>
                                            {/each}
                                        </div>
                                        <div class="flex justify-between text-xs text-gray-400">
                                            <span>{question.lowLabel}</span>
                                            <span>{question.highLabel}</span>
                                        </div>
                                    </div>
                                {:else if question.type === "number"}
                                    <input type="number" min="0" value={textValue(question.id)} oninput={(e) => setNumber(question.id, e.currentTarget.value)} class="w-32 rounded-xl border border-gray-200 bg-white px-3 py-2 text-gray-800 focus:border-indigo-400 focus:outline-none" />
                                {:else if question.type === "text"}
                                    <input
                                        type="text"
                                        placeholder={question.placeholder}
                                        value={textValue(question.id)}
                                        oninput={(e) => setText(question.id, e.currentTarget.value)}
                                        class="w-full rounded-xl border border-gray-200 bg-white px-3 py-2 text-gray-800 focus:border-indigo-400 focus:outline-none"
                                    />
                                {:else if question.type === "textarea"}
                                    <textarea
                                        rows="3"
                                        placeholder={question.placeholder}
                                        value={textValue(question.id)}
                                        oninput={(e) => setText(question.id, e.currentTarget.value)}
                                        class="w-full rounded-xl border border-gray-200 bg-white px-3 py-2 text-gray-800 focus:border-indigo-400 focus:outline-none"></textarea>
                                {/if}
                            </div>
                        {/if}
                    {/each}
                </div>
            </section>
        {/each}

        <button type="submit" disabled={submitting} class="w-full rounded-2xl bg-indigo-500 px-6 py-3 font-semibold text-white shadow-sm transition hover:bg-indigo-600 disabled:opacity-50">
            {t.submit}
        </button>
    </form>
</div>
