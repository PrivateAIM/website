<template>
    <div class="legal-container">
        <PageHeader :title="pageTitle" />

        <div class="legal-content">
            <section class="legal-section">
                <p>
                    <ITranslate path="imprint.information.legalBasis" />
                </p>
                <p class="address">
                    <b><ITranslate path="imprint.information.entity" /></b><br>
                    <ITranslate path="imprint.information.department" /><br>
                    <ITranslate path="imprint.information.institution" /><br>
                    <ITranslate path="imprint.information.building" /><br>
                    <ITranslate path="imprint.information.address1" /><br>
                    <ITranslate path="imprint.information.address2" />
                </p>
            </section>

            <section class="legal-section">
                <h2><ITranslate path="imprint.information.contact.title" /></h2>
                <p>
                    <ITranslate path="imprint.information.contact.phone" />: +49 7071 29 70457<br>
                    <ITranslate path="imprint.information.contact.email" />:
                    <a href="mailto:oliver.kohlbacher@uni-tuebingen.de">oliver.kohlbacher@uni-tuebingen.de</a>
                </p>
            </section>

            <section class="legal-section">
                <h2><ITranslate path="imprint.responsible.title" /></h2>
                <p>
                    <ITranslate path="imprint.responsible.text" />
                </p>
            </section>

            <section class="legal-section">
                <h2><ITranslate path="imprint.disclaimer.links.title" /></h2>
                <p>
                    <ITranslate path="imprint.disclaimer.links.text" />
                </p>
            </section>
        </div>
    </div>
</template>

<script setup lang="ts">
import PageHeader from '@/components/PageHeader.vue';
import { useTranslation } from '@/i18n';

const pageTitle = useTranslation('imprint.title');
</script>

<style scoped>
.legal-container {
  width: 100%;
}



.legal-content {
  max-width: 800px;
  margin: 0 auto;
  padding: 3rem 1rem 5rem;
  color: var(--text-color);
}

.legal-section {
  margin-bottom: 3rem;
}

h2 {
  font-size: 1.5rem;
  font-weight: 700;
  margin-bottom: 1.5rem;
  color: var(--text-color);
  border-bottom: 1px solid var(--border-color);
  padding-bottom: 0.5rem;
}

h3 {
  font-size: 1.2rem;
  font-weight: 600;
  margin: 1.5rem 0 1rem;
  color: var(--text-color);
}

p {
  margin-bottom: 1.2rem;
  line-height: 1.6;
}

.address {
  font-style: normal;
}

strong {
  font-weight: 600;
}

/* Responsive adjustments */
@media (max-width: 768px) {


  .legal-content {
    padding: 2rem 1rem 3rem;
  }
}
</style>
