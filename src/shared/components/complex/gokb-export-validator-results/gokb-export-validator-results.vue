<template>
  <gokb-section
    :sub-title="$t('header.results')"
  >
    <v-row
      v-if="validatorResult.errors.missingColumns.length > 0 || validatorResult.errors.invalidColumns.length > 0 "
      class="pa-4"
    >
      <v-col>
        <h4>{{ $t('kbart.processing.error.structure', 2) }}</h4>
        <ul>
          <li
            v-for="er in validatorResult.errors.missingColumns"
            :key="er"
            class="ml-4">
            {{ $t('kbart.errors.missingCols' ) + ' ' + er }}
          </li>
        </ul>
        <ul>
          <li
            v-for="er in validatorResult.errors.invalidColumns"
            :key="er"
            class="ml-4">
            {{ $t('kbart.errors.invalidCols' ) + ' ' + er }}
          </li>
        </ul>
      </v-col>

      <v-col>
        <v-alert type="error" v-if="!hideAlerts && validatorResult.errors.invalidColumns.length > 0">
          {{ $t('kbart.errors.version.phase3' ) }}
        </v-alert>

        <v-alert type="error" v-else-if="!hideAlerts">
          {{ $t('kbart.validator.alert.error' ) }}
        </v-alert>
      </v-col>
    </v-row>

    <v-row
      v-if="validatorResult.warnings.missingColumns.length > 0"
      class="pa-4"
    >
      <v-col>
        <h4>{{ $t('kbart.processing.warning.structure', 2) }}</h4>
        <ul>
          <li
            v-for="w in validatorResult.warnings.missingColumns"
            :key="w"
            class="ml-4">
            {{ $t('kbart.errors.missingCols' ) + ' ' + w }}
          </li>
        </ul>
      </v-col>
      <v-col>
        <v-alert type="warning" v-if="!hideAlerts">
          {{ $t('kbart.validator.alert.warning' ) }}
        </v-alert>
      </v-col>
    </v-row>
    <v-row
      v-if="showRowResults"
      class="pa-4"
    >
      <v-col>
        <h4>
          {{ $t('kbart.processing.rowStats') }}
        </h4>
        <span class="mr-4">{{ $t('kbart.processing.total.label') }}: {{ validatorResult.rows.total || '0' }}</span>
        <span class="mr-4">{{ $t('kbart.processing.warning.label', 2) }}: {{ validatorResult.rows.warning || '0' }}</span>
        <span class="mr-4">{{ $t('kbart.processing.error.label', 2) }}: {{ validatorResult.rows.error || '0' }}</span>
      </v-col>
    </v-row>
    <v-row
      v-if="validatorResult.rows.error > 0"
      class="px-4"
    >
      <v-col>
        <h4>
          {{ $t('kbart.processing.error.fields') }}
        </h4>
        <ul
          v-for="(val, col) in counts.errors"
          :key="col"
          class="ml-4"
        >
          <li>
            <b>{{ col }}</b> - {{ val }}
          </li>
        </ul>
      </v-col>
      <v-col>
        <v-alert type="error" v-if="!hideAlerts">
          {{ $t('kbart.validator.alert.rowError' )  }}
        </v-alert>
      </v-col>
    </v-row>
    <v-row
      v-if="validatorResult.rows.warning > 0"
      class="px-4"
    >
      <v-col>
        <h4>
          {{ $t('kbart.processing.warning.fields') }}
        </h4>
        <ul
          v-for="(val, col) in counts.warnings"
          :key="col"
          class="ml-4"
        >
          <li>
            <b>{{ col }}</b> - {{ val }}
          </li>
        </ul>
      </v-col>
    </v-row>
    <v-row
      v-if="validatorResult.rows.error > 0 || validatorResult.rows.warning > 0"
      class="pa-4"
    >
      <v-col>
        <v-expansion-panels>
          <v-expansion-panel>
            <v-expansion-panel-title>
              {{ $t('kbart.processing.error.label', 2) }}
              <v-chip pill class="ml-3" color="error">{{ errors.length }}</v-chip>
            </v-expansion-panel-title>
            <v-expansion-panel-text>
              <v-data-table
                :items="errors"
                :headers="errorHeaders"
                width="1000px"
                :sort-by="[{key: 'row', order: 'asc'}]"
              />
            </v-expansion-panel-text>
          </v-expansion-panel>
          <v-expansion-panel>
            <v-expansion-panel-title>
              {{ $t('kbart.processing.warning.label', 2) }}
              <v-chip pill class="ml-3" color="warning">{{ warnings.length }}</v-chip>
            </v-expansion-panel-title>
            <v-expansion-panel-text>
              <v-data-table
                :items="warnings"
                :headers="errorHeaders"
                :sort-by="[{key: 'row', order: 'asc'}]"
              >
              </v-data-table>
            </v-expansion-panel-text>
          </v-expansion-panel>
        </v-expansion-panels>
      </v-col>
    </v-row>
  </gokb-section>

  <gokb-button
    v-if="exportableDataExists"
    :color=buttonColor
    :disabled=disabled
    @click="exportResults"
  >
    {{ $t('kbart.processing.exportResult.label') }}
  </gokb-button>

</template>

<script>
  import exportServices from "@/shared/services/export-services";

  export default {
    name: 'GokbExportValidatorResults',
    props: {
      validatorResult: {
        type: Object,
        required: true,
      },
      selectedFile: {
        type: File,
        required: false
      },
      label: {
        type: String,
        required: false,
        default: '',
      },
      disabled: {
        type: Boolean,
        required: false,
        default: false,
      },
      buttonColor: {
        type: String,
        required: false,
        default: 'green'
      },
      hideAlerts: {
        type: Boolean,
        required: false,
        default: false
      }
    },
    data () {
      return {
        errors: [],
        warnings: [],
        counts: {
          errors: {},
          warnings: {}
        }
      }
    },
    created () {
      this.mapResults()
    },
    computed: {
      errorHeaders() {
        return [
          {title: this.$i18n.t('kbart.row.label'), align: 'start', width: '10%', value: 'row', groupable: false},
          {title: this.$i18n.t('kbart.column.label'), align: 'start', width: '15%', value: 'column'},
          {title: this.$i18n.t('kbart.errors.reason.label'), align: 'start', value: 'reason'},
        ]
      },
      showRowResults() {
        return (this.validatorResult.errors.missingColumns.length === 0 || this.validatorResult.errors.invalidColumns.length === 0)
      },
      exportableDataExists() {
        return (this.validatorResult.errors.missingColumns.length > 0 || this.validatorResult.warnings.missingColumns.length > 0
          || this.validatorResult.warnings.single?.length > 0 || this.validatorResult.errors.single?.length > 0
          || this.validatorResult.errors.invalidColumns.length > 0)
      }
    },
    watch: {
      validatorResult () {
        this.mapResults()
      }
    },
    methods: {
      mapResults () {
        let typedReport = !!this.validatorResult.errors.type || !!this.validatorResult.warnings.type


        if (typedReport) {
          this.counts.warnings = this.validatorResult.errors.type
        }

        Object.entries(this.validatorResult.errors.rows).forEach(([rownum, colobj]) => {
          Object.entries(colobj).forEach(([colname, eo]) => {
            this.errors.push({ row: rownum, column: colname, reason: this.$i18n.t(eo.messageCode, eo.args)})

            if (!typedReport) {
              if (!this.counts.errors[colname]) {
                this.counts.errors[colname] = 1
              } else {
                this.counts.errors[colname]++
              }
            }
          })
        })

        if (typedReport) {
          this.counts.warnings = this.validatorResult.warnings.type
        }

        Object.entries(this.validatorResult.warnings.rows).forEach(([rownum, colobj]) => {
          Object.entries(colobj).forEach(([colname, wo]) => {
            this.warnings.push({
              row: rownum,
              column: colname,
              reason: this.$i18n.t(wo.messageCode, wo.args)
            })

            if (!typedReport) {
              if (!this.counts.warnings[colname]) {
                this.counts.warnings[colname] = 1
              } else {
                this.counts.warnings[colname]++
              }
            }
          })
        })
      },
      exportResults () {
        let that = this
        let allResults = []
        let structureWarnings = []
        this.validatorResult.warnings.missingColumns.forEach(function(sw) {
          let mc = {}
          mc.column = sw
          mc.row = 'n.a.'
          mc.reason = that.$i18n.t('kbart.errors.missingCols')
          mc.type = that.$i18n.t('kbart.processing.warning.structure', 1)
          structureWarnings.push(mc)
        })
        allResults.push(...structureWarnings)

        let structureErrors = []
        this.validatorResult.errors.missingColumns.forEach(function(se) {
          let mc = {}
          mc.column = se
          mc.row = 'n.a.'
          mc.reason = that.$i18n.t('kbart.errors.missingCols')
          mc.type = that.$i18n.t('kbart.processing.error.structure', 1)
          structureErrors.push(mc)
        })
        this.validatorResult.errors.invalidColumns.forEach(function(se) {
          let mc = {}
          mc.column = se
          mc.row = 'n.a.'
          mc.reason = that.$i18n.t('kbart.errors.invalidCols')
          mc.type = that.$i18n.t('kbart.processing.error.structure', 1)
          structureErrors.push(mc)
        })

        allResults.push(...structureErrors)

        let warnings = this.validatorResult.warnings.single
        warnings.forEach(function(w) {
          w.type = that.$i18n.t('kbart.processing.warning.label', 1)
        })
        allResults.push(...warnings)
        let errors = this.validatorResult.errors.single
        errors.forEach(function(e) {
          e.type = that.$i18n.t('kbart.processing.error.label', 1)
        })
        allResults.push(...errors)

        let fileName = this.selectedFile ? 'GOKB-Validation_'.concat(this.selectedFile.name.split('.')[0]).concat('.csv') : 'GOKB-KBART-Import-Validation.csv'

        exportServices.toTsv([{
            text: this.$i18n.t('kbart.row.label', 1),
            value: 'row'
          },
            {
              text: this.$i18n.t('kbart.column.label', 1),
              value: 'column'
            },
            {
              text: this.$i18n.t('kbart.errors.reason.label', 1),
              value: 'reason'
            },
            {
              text: this.$i18n.t('kbart.processing.type.label'),
              value: 'type'
            }],
          allResults,
          {'filename' : fileName}
        )

      },
    }
  }

</script>
