<template>
  <b-container class="awards-page">
    <div class="page-header">
      <p class="page-kicker">Recognition</p>
      <h1 class="page-title">Awards</h1>
    </div>
    <div class="year-tabs" role="tablist" aria-label="Choose a year">
      <button
        v-for="year in years"
        :key="year"
        type="button"
        role="tab"
        class="year-tab"
        :class="{ active: year === selectedYear }"
        :aria-selected="year === selectedYear ? 'true' : 'false'"
        @click="selectedYear = year"
      >{{ year }}</button>
      <button
        type="button"
        role="tab"
        class="year-tab"
        :class="{ active: selectedYear === 'all' }"
        :aria-selected="selectedYear === 'all' ? 'true' : 'false'"
        @click="selectedYear = 'all'"
      >All years</button>
    </div>
    <b-row
      v-for="year in visibleYears"
      :key="year"
      class="award-year"
    >
      <b-col cols="12" md="2">
        <p class="year-label">{{ year }}</p>
      </b-col>
      <b-col cols="12" md="10">
        <b-row>
          <b-col
            v-for="award in groupedAwards.get(year)"
            :key="`${award.name}-${award.recipients}`"
            cols="12"
            md="6"
            xl="4"
            class="mb-4"
          >
            <div class="award-card">
              <button
                class="award-image-wrapper"
                type="button"
                @click="showAwardImage(award)"
              >
                <img
                  v-if="award.image"
                  :src="require(`../assets/images/awards/${award.image}`)"
                  :alt="`${award.name} - ${award.recipients}`"
                  class="award-image"
                  :style="award.imagePosition ? { objectPosition: award.imagePosition } : null"
                />
              </button>
              <div class="award-content">
                <strong>{{ award.name }}</strong>
                <p class="award-meta" v-if="award.event">{{ award.event }}</p>
                <p v-if="award.recipients" class="award-recipient">{{ award.recipients }}</p>
                <p v-if="award.description" class="award-description">
                  {{ award.description }}
                </p>
                <ul v-if="award.items" class="award-list">
                  <li v-for="item in award.items" :key="item.name">
                    <strong>{{ item.name }}</strong>
                    <span>{{ item.recipients }}</span>
                  </li>
                </ul>
              </div>
            </div>
          </b-col>
        </b-row>
      </b-col>
    </b-row>
    <b-modal v-model="showModal" size="xl" hide-footer centered>
      <template #modal-title>
        <span v-if="selectedAward">{{ selectedAward.name }}</span>
      </template>
      <div class="modal-image-container" v-if="selectedAward">
        <img
          :src="require(`../assets/images/awards/${selectedAward.image}`)"
          :alt="`${selectedAward.name} - ${selectedAward.recipients}`"
          class="modal-image"
        />
      </div>
    </b-modal>
  </b-container>
</template>

<script>
import { group } from "d3-array";

export default {
  data() {
    return {
      awards: [
        {
          name: "IBRO Travel Award",
          event: "International Brain Research Organization (IBRO), Neuroscience 2026",
          year: "2026",
          recipients: "Anisha S Menon",
          description: "Received an IBRO travel award to attend and present her research at the Society for Neuroscience meeting, Neuroscience 2026.",
          image: "Anisha_SFN.jpeg",
          imagePosition: "0% 20%",
        },
        {
          name: "SfN Trainee Professional Development Award (TPDA)",
          event: "Society for Neuroscience, Neuroscience 2026",
          year: "2026",
          recipients: "Yogesh Sahu",
          description: "Recognised by SfN for his scientific promise and selected to receive professional development support at Neuroscience 2026.",
          image: "Yogesh_SFN.jpeg",
          imagePosition: "100% 20%",
        },
        {
          name: "IAN Best Poster Award",
          event: "Indian Academy of Neuroscience (IAN), 2026",
          year: "2026",
          recipients: "Dhanuush Balakannan",
          description: "This win marks the lab’s fifth consecutive IAN Best Poster Award, continuing an unbroken streak from 2022 to 2026.",
          image: "Dhanuush_poster_award.jpeg",
        },
        {
          name: "ISDN 2027 Travel Award",
          event: "International Society for Developmental Neuroscience (ISDN 2027)",
          year: "2026",
          recipients: "Anisha S Menon",
          description: "Awarded US$400 in travel support to attend ISDN 2027, held from 1–5 February 2027 at JNCASR, Bengaluru.",
          image: "Anisha_Travel.png",
        },
        {
          name: "ISDN 2027 Travel Award",
          event: "International Society for Developmental Neuroscience (ISDN 2027)",
          year: "2026",
          recipients: "Rutuja Pendharkar",
          description: "Awarded US$400 in travel support to attend ISDN 2027, held from 1–5 February 2027 at JNCASR, Bengaluru.",
          image: "Rutuja.png",
        },
        {
          name: "ISDN 2027 Travel Award",
          event: "International Society for Developmental Neuroscience (ISDN 2027)",
          year: "2026",
          recipients: "Aarthi Sukumar",
          description: "Awarded US$400 in travel support to attend ISDN 2027, held from 1–5 February 2027 at JNCASR, Bengaluru.",
          image: "Aarthi.png",
        },
        {
          name: "IAN Travel Award",
          event: "Indian Academy of Neuroscience (IAN), 2026",
          year: "2026",
          recipients: "Athul Narayan PS",
          description: "Awarded in support of Athul’s participation and research presentation at the 2026 IAN meeting.",
          image: "Athul_Travel_award.jpeg",
        },
        {
          name: "SfN Trainee Professional Development Award (TPDA)",
          event: "Society for Neuroscience, Neuroscience 2026",
          year: "2026",
          recipients: "Yogesh Sahu",
          description: "Recognised by SfN for his scientific promise and selected to receive professional development support at Neuroscience 2026.",
          image: "Yogesh_Travel.jpeg",
        },
        {
          name: "IAN John Miller Travel Award",
          event: "Indian Academy of Neuroscience (IAN), 2026",
          year: "2026",
          recipients: "Dhruva Kesireddy",
          description: "Received the John Miller Travel Award in support of his conference participation and research presentation.",
          image: "Dhruva_Travel_award.jpeg",
        },
        {
          name: "CCMB Open Day Best Exhibit Award",
          event: "CCMB Open Day 2026",
          year: "2026",
          recipients: "Venkatesh Lab",
          description: "The lab won first prize for creating an engaging and memorable public-science exhibit at CCMB Open Day 2026.",
          image: "Open_Day_2026.jpeg",
        },
        {
          name: "IBRO/SfN Travel Grant",
          event: "International Brain Research Organization / Society for Neuroscience, 2026",
          year: "2026",
          recipients: "Anisha S Menon",
          description: "Awarded US$2,500 in travel support to attend and present her research at the Society for Neuroscience meeting in Washington, DC, USA, in November 2026.",
          image: "Anisha_2026_award.jpeg",
        },
        {
          name: "Lalita and Ravindranath International Travel Award (IAN)",
          event: "Indian Academy of Neuroscience",
          year: "2026",
          recipients: "Dr. Manojkumar Kumaran",
          image: "Manoj_2026_award.jpeg",
        },
        {
          name: "Young Investigator Meeting Award",
          event: "18th Young Investigator Meeting (YIM 2026), March 2026",
          year: "2026",
          recipients: "Dr. Shringika Soni",
          image: "Shringika_YIM 2026.jpg",
        },
        {
          name: "CMMDR Best Poster Award",
          event: "Cellular And Molecular Mechanisms of Development and Regeneration",
          year: "2026",
          recipients: "Anisha S Menon, Athul Narayan PS, Dr. Manoj Kumar Kumaran",
          image: "CMMDR_2026.jpeg",
        },
        {
          name: "IAN Best Poster Award",
          event: "Indian Academy of Neuroscience",
          year: "2025",
          recipients: "Rutuja Pendharkar",
          image: "IAN_2025_Rutuja.jpeg",
        },
        {
          name: "IAN John Miller Travel Award",
          event: "Indian Academy of Neuroscience",
          year: "2025",
          recipients: "Dr. Shringika Soni",
          image: "IAN_2025_Shringika.jpeg",
        },
        {
          name: "She Inspires Award",
          event: "IndiaBioscience",
          year: "2025",
          recipients: "Dr. Shringika Soni",
          image: "Shringika_she_insipire_2025.jpg",
        },
        {
          name: "IAN Short Talk Award",
          event: "Indian Academy of Neuroscience",
          year: "2025",
          recipients: "Yogesh Sahu",
          image: "IAN_2025_Yogesh.jpeg",
        },
        {
          name: "IAN Short Talk Award",
          event: "Indian Academy of Neuroscience",
          year: "2025",
          recipients: "Katha Sanyal",
          image: "IAN_205_Katha.jpeg",
        },
        {
          name: "Invited Talk",
          event:
            "21st Annual NRSM Conference, BioSculptors: Models Decoding Life",
          year: "2025",
          recipients: "Yogesh Sahu",
          image: "Yogesh_2025_NRSM.jpeg",
        },
        {
          name: "SNCI Best Poster Award",
          year: "2025",
          recipients: "Rutuja Pendharkar and Yogesh Sahu",
          image: "SNCI_2025.jpeg",
        },
        {
          name: "CCMB Open Day Best Stall Award",
          year: "2025",
          recipients: "Venkatesh Lab",
          image: "Open_data_2025.jpeg",
        },
        {
          name: "IAN 2024 Awards",
          event: "Indian Academy of Neuroscience",
          year: "2024",
          items: [
            {
              name: "IAN Suttee Nag Prize for poster presentation",
              recipients: "Katha Sanyal",
            },
            {
              name: "IAN Travel Award",
              recipients: "Dr. Manoj Kumar Kumaran",
            },
            {
              name: "IAN John Miller Travel Award",
              recipients: "Rutuja Pendharkar",
            },
          ],
          image: "IAN_2024.jpeg",
        },
        {
          name: "CMMDR Best Poster Award",
          event: "Cellular And Molecular Mechanisms of Development and Regeneration",
          year: "2024",
          recipients: "Anisha S Menon",
          image: "CMMDR_Anisha_2024.jpeg",
        },
        {
          name: "CCMB Open Day Best Stall Award",
          year: "2024",
          recipients: "Venkatesh Lab",
          image: "Open_Day_2024.jpeg",
        },
        {
          name: "CCMB Open Day Best Guide Award",
          year: "2024",
          recipients: "Dhruva Kesireddy",
          image: "Best_Guide_Dhruva_OpenDay_2024.jpeg",
        },
        {
          name: "CCMB Open Day Best Guide Award",
          year: "2024",
          recipients: "Soupayan Banerjee",
          image: "Best_Guide_Soupayan_Open_Day_2024.jpeg",
        },
        {
          name: "IAN Best Poster Award",
          event: "Indian Academy of Neuroscience",
          year: "2023",
          recipients: "Anisha S Menon",
          image: "IAN_2023_Aisha.jpeg",
        },
        {
          name: "CCMB Open Day Best Stall Award",
          year: "2023",
          recipients: "Venkatesh Lab",
          image: "OpenDay_2023.jpeg",
        },
        {
          name: "IAN Best Poster Award",
          event: "Indian Academy of Neuroscience",
          year: "2022",
          recipients: "Yogesh Sahu",
          image: "IAN_2022_Yogesh.jpeg",
        },
      ],
      selectedYear: null,
      selectedAward: null,
      showModal: false,
    };
  },
  computed: {
    groupedAwards() {
      return group(this.awards, (award) => award.year);
    },
    years() {
      return Array.from(this.groupedAwards.keys()).sort((a, b) => Number(b) - Number(a));
    },
    visibleYears() {
      return this.selectedYear === "all" ? this.years : [this.selectedYear];
    },
  },
  created() {
    this.selectedYear = this.years[0] || "all";
  },
  methods: {
    showAwardImage(award) {
      if (!award.image) {
        return;
      }

      this.selectedAward = award;
      this.showModal = true;
    },
  },
};
</script>

<style scoped>
.awards-page {
  padding-bottom: 56px;
  padding-top: 56px;
}

.year-tabs {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin: 0 0 36px;
}

.year-tab {
  background: transparent;
  border: 1px solid var(--color-border-strong);
  border-radius: 999px;
  color: var(--color-ink-soft);
  cursor: pointer;
  font-size: 0.92rem;
  font-variant-numeric: tabular-nums;
  font-weight: 600;
  padding: 7px 18px;
  transition: background 0.15s ease, border-color 0.15s ease, color 0.15s ease;
}

.year-tab:hover {
  border-color: var(--color-ink);
  color: var(--color-ink);
}

.year-tab.active {
  background: var(--color-accent);
  border-color: var(--color-accent);
  color: var(--color-accent-contrast);
}

.year-tab:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 2px;
}

.award-year {
  margin-bottom: 36px;
}

.year-label {
  color: var(--color-accent);
  font-family: var(--font-heading);
  font-size: 1.5rem;
  font-weight: 600;
}

.award-card {
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  color: var(--color-ink);
  display: flex;
  flex-direction: column;
  font-family: var(--font-body) !important;
  font-size: 1rem;
  height: 100%;
  overflow: hidden;
  transition: box-shadow 0.15s ease, transform 0.15s ease;
}

.award-card:hover {
  box-shadow: var(--shadow-sm);
  transform: translateY(-2px);
}

.award-image-wrapper {
  background: var(--color-surface-muted);
  border: 0;
  border-bottom: 1px solid var(--color-border);
  cursor: pointer;
  display: block;
  height: 220px;
  overflow: hidden;
  padding: 0;
  width: 100%;
}

.award-image {
  height: 100%;
  object-fit: cover;
  width: 100%;
}

.award-content {
  flex: 1;
  padding: 18px;
}

.award-content strong {
  color: var(--color-ink);
  font-family: var(--font-heading);
  font-size: 1.08rem;
  font-weight: 600;
}

.award-content p {
  color: var(--color-ink-soft);
  font-size: 0.92rem;
  margin: 6px 0 0;
}

.award-list {
  list-style: none;
  margin: 10px 0 0;
  padding: 0;
}

.award-list li {
  margin-top: 10px;
}

.award-list strong,
.award-list span {
  display: block;
  font-size: 0.9rem;
}

.award-list strong {
  color: var(--color-ink);
}

.award-list span {
  color: var(--color-muted);
  font-weight: normal;
}

.award-meta {
  font-style: italic;
}

.award-recipient {
  color: var(--color-ink) !important;
  font-weight: 600;
}

.award-description {
  border-top: 1px solid var(--color-border);
  line-height: 1.55;
  margin-top: 12px !important;
  padding-top: 12px;
}

.modal-image-container {
  text-align: center;
}

.modal-image {
  border-radius: var(--radius-sm);
  max-height: 80vh;
  max-width: 100%;
  object-fit: contain;
}

@media (max-width: 600px) {
  .award-image-wrapper {
    height: 240px;
    width: 100%;
  }
}
</style>
