<template>
    <v-container fluid class="pa-0">
        <v-card>
            <v-card-title class="d-flex align-center">
                <v-icon class="mr-2">mdi-xml</v-icon>
                XML Preview
                <v-spacer></v-spacer>
                <!-- Search input -->
                <v-text-field
                    v-if="xmlContent"
                    v-model="searchQuery"
                    placeholder="Search in XML"
                    density="compact"
                    hide-details
                    class="mx-2"
                    style="max-width: 200px"
                    prepend-inner-icon="mdi-magnify"
                    clearable
                    @update:model-value="searchInXml"></v-text-field>
                <!-- Line wrap toggle -->
                <v-btn
                    v-if="xmlContent"
                    icon
                    variant="text"
                    :title="wordWrapEnabled ? 'Disable word wrap' : 'Enable word wrap'"
                    @click="toggleWordWrap">
                    <v-icon>{{ wordWrapEnabled ? 'mdi-wrap-disabled' : 'mdi-wrap' }}</v-icon>
                </v-btn>
                <!-- Line numbers toggle -->
                <v-btn
                    v-if="xmlContent"
                    icon
                    variant="text"
                    :title="showLineNumbers ? 'Hide line numbers' : 'Show line numbers'"
                    @click="showLineNumbers = !showLineNumbers">
                    <v-icon>mdi-format-list-numbered</v-icon>
                </v-btn>
                <!-- Download button -->
                <v-btn v-if="xmlContent" icon variant="text" title="Download XML" @click="downloadXml">
                    <v-icon>mdi-download</v-icon>
                </v-btn>
                <!-- Copy button -->
                <v-btn v-if="xmlContent" icon variant="text" title="Copy to clipboard" @click="copyToClipboard">
                    <v-icon>{{ hasCopied ? 'mdi-check' : 'mdi-content-copy' }}</v-icon>
                </v-btn>
            </v-card-title>
            <v-divider></v-divider>
            <!-- Search results indicator -->
            <v-card-subtitle v-if="searchResults.length > 0" class="d-flex align-center">
                <span>{{ searchResults.length }} results found</span>
                <v-spacer></v-spacer>
                <v-btn-group density="comfortable" variant="outlined">
                    <v-btn
                        size="small"
                        :disabled="currentSearchIndex <= 0"
                        title="Previous result"
                        @click="navigateSearchResult(-1)">
                        <v-icon>mdi-chevron-up</v-icon>
                    </v-btn>
                    <v-btn
                        size="small"
                        :disabled="currentSearchIndex >= searchResults.length - 1"
                        title="Next result"
                        @click="navigateSearchResult(1)">
                        <v-icon>mdi-chevron-down</v-icon>
                    </v-btn>
                </v-btn-group>
                <span class="ml-2">{{ currentSearchIndex + 1 }} of {{ searchResults.length }}</span>
            </v-card-subtitle>
            <v-card-text>
                <div v-if="loading" class="d-flex justify-center align-center" style="min-height: 200px">
                    <v-progress-circular indeterminate color="primary"></v-progress-circular>
                </div>
                <div v-else-if="error" class="error-message pa-4 text-center">
                    <v-icon color="error" size="large" class="mb-2">mdi-alert-circle</v-icon>
                    <div>{{ error }}</div>
                </div>
                <div v-else-if="!xmlContent" class="no-content pa-4 text-center">No XML content available</div>
                <div v-else class="xml-container" :class="{ 'word-wrap-enabled': wordWrapEnabled }">
                    <div v-if="xmlTableOfContents.length > 0" class="xml-toc">
                        <div class="xml-toc-title">Contents</div>
                        <div
                            v-for="entry in visibleTocEntries"
                            :key="entry.id"
                            class="xml-toc-item"
                            :style="{ paddingLeft: `${Math.min(entry.level, 6) * 12 + 8}px` }">
                            <button
                                v-if="entry.hasChildren"
                                type="button"
                                class="xml-toc-toggle"
                                :title="isTocEntryCollapsed(entry.id) ? 'Expand section' : 'Collapse section'"
                                @click.stop="toggleTocEntry(entry.id)">
                                <v-icon size="x-small">
                                    {{ isTocEntryCollapsed(entry.id) ? 'mdi-chevron-right' : 'mdi-chevron-down' }}
                                </v-icon>
                            </button>
                            <span v-else class="xml-toc-toggle-placeholder"></span>
                            <button
                                type="button"
                                class="xml-toc-link"
                                :class="{ 'xml-toc-item-active': activeTocLine === entry.lineNumber }"
                                :title="entry.path"
                                @click="navigateToTocEntry(entry.lineNumber)">
                                <span class="xml-toc-label">{{ entry.label }}</span>
                                <span class="xml-toc-line">L{{ entry.lineNumber }}</span>
                            </button>
                        </div>
                    </div>
                    <!-- Line numbers column -->
                    <div v-if="showLineNumbers" ref="lineNumbersContainer" class="line-numbers">
                        <div
                            v-for="n in lineCount"
                            :key="n"
                            :class="{ 'highlighted-line': highlightedLineNumbers.includes(n) }">
                            {{ n }}
                        </div>
                    </div>
                    <!-- XML content with highlighting -->
                    <pre
                        ref="xmlContainer"
                        class="xml-content"
                        :class="{ 'with-line-numbers': showLineNumbers }"
                        @scroll="syncScroll">
                        <code ref="codeElement" class="language-xml" v-html="formattedXml"></code>
                    </pre>
                </div>
            </v-card-text>
        </v-card>
    </v-container>
</template>

<script lang="ts" setup>
    /* eslint-disable simple-import-sort/imports */
    import Prism from 'prismjs';
    import 'prismjs/themes/prism.css';
    import 'prismjs/components/prism-markup';
    /* eslint-enable simple-import-sort/imports */
    import { computed, nextTick, onMounted, ref, watch } from 'vue';
    import { useSMRepositoryClient } from '@/composables/Client/SMRepositoryClient';

    const props = defineProps({
        submodelElementData: {
            type: Object as () => any,
            default: () => ({}),
        },
    });

    const xmlContent = ref<string>('');
    const formattedXml = ref<string>('');
    const loading = ref<boolean>(false);
    const error = ref<string | null>(null);
    const hasCopied = ref<boolean>(false);
    const xmlContainer = ref<HTMLElement | null>(null);
    const codeElement = ref<HTMLElement | null>(null);
    const wordWrapEnabled = ref<boolean>(true);
    const showLineNumbers = ref<boolean>(true);
    const searchQuery = ref<string>('');
    const searchResults = ref<number[]>([]);
    const currentSearchIndex = ref<number>(0);
    const highlightedLineNumbers = ref<number[]>([]);
    const lineNumbersContainer = ref<HTMLElement | null>(null);
    const activeTocLine = ref<number | null>(null);
    type XmlTocEntry = {
        id: string;
        label: string;
        level: number;
        lineNumber: number;
        path: string;
        parentId: string | null;
        hasChildren: boolean;
    };
    const xmlTableOfContents = ref<XmlTocEntry[]>([]);
    const collapsedTocEntries = ref<Record<string, boolean>>({});

    // Computed properties
    const lineCount = computed(() => {
        if (!formattedXml.value) return 0;
        return formattedXml.value.split('\n').length;
    });
    const visibleTocEntries = computed(() => {
        const idToEntryMap = new Map(xmlTableOfContents.value.map((entry) => [entry.id, entry]));

        return xmlTableOfContents.value.filter((entry) => {
            let parentId = entry.parentId;

            while (parentId) {
                if (collapsedTocEntries.value[parentId]) {
                    return false;
                }

                parentId = idToEntryMap.get(parentId)?.parentId ?? null;
            }

            return true;
        });
    });

    // Composables
    const { fetchAttachmentFile } = useSMRepositoryClient();

    onMounted(() => {
        if (typeof window !== 'undefined') {
            window.Prism = window.Prism || Prism;
        }

        initialize();
    });

    // Watchers
    watch(
        () => props.submodelElementData,
        () => {
            initialize();
        }
    );

    // Apply highlighting whenever xmlContent changes
    watch(xmlContent, () => {
        highlightXml();
        buildXmlTableOfContents(xmlContent.value);
    });

    // Reset search when XML content changes
    watch(xmlContent, () => {
        searchQuery.value = '';
        searchResults.value = [];
        highlightedLineNumbers.value = [];
        activeTocLine.value = null;
    });

    // Watch for search query changes
    watch(searchQuery, () => {
        if (searchQuery.value === '') {
            searchResults.value = [];
            highlightedLineNumbers.value = [];
        } else {
            searchInXml();
        }
    });

    function toggleWordWrap(): void {
        wordWrapEnabled.value = !wordWrapEnabled.value;
    }

    function searchInXml(): void {
        searchResults.value = [];
        highlightedLineNumbers.value = [];
        currentSearchIndex.value = 0;

        if (!searchQuery.value || !xmlContent.value) return;

        const lines = xmlContent.value.split('\n');
        const query = searchQuery.value.toLowerCase();

        lines.forEach((line: string, index: number) => {
            if (line.toLowerCase().includes(query)) {
                searchResults.value.push(index + 1);
            }
        });

        if (searchResults.value.length > 0) {
            highlightedLineNumbers.value = [searchResults.value[0]];
            scrollToLine(searchResults.value[0]);
        }
    }

    function navigateSearchResult(direction: number): void {
        if (searchResults.value.length === 0) return;

        currentSearchIndex.value += direction;

        if (currentSearchIndex.value < 0) {
            currentSearchIndex.value = 0;
        } else if (currentSearchIndex.value >= searchResults.value.length) {
            currentSearchIndex.value = searchResults.value.length - 1;
        }

        const lineNumber = searchResults.value[currentSearchIndex.value];
        highlightedLineNumbers.value = [lineNumber];
        scrollToLine(lineNumber);
    }

    function navigateToTocEntry(lineNumber: number): void {
        highlightedLineNumbers.value = [lineNumber];
        scrollToLine(lineNumber);
    }

    function toggleTocEntry(entryId: string): void {
        collapsedTocEntries.value[entryId] = !collapsedTocEntries.value[entryId];
    }

    function isTocEntryCollapsed(entryId: string): boolean {
        return collapsedTocEntries.value[entryId] ?? true;
    }

    function scrollToLine(lineNumber: number): void {
        nextTick(() => {
            if (!xmlContainer.value) return;

            const lineHeight = 21;
            const containerTop = xmlContainer.value.getBoundingClientRect().top;
            const scrollTo = (lineNumber - 1) * lineHeight;
            activeTocLine.value = lineNumber;

            xmlContainer.value.scrollTop = scrollTo - containerTop - 100;
        });
    }

    function buildXmlTableOfContents(xml: string): void {
        if (!xml) {
            xmlTableOfContents.value = [];
            collapsedTocEntries.value = {};
            return;
        }

        const lines = xml.split('\n');
        const stack: { id: string; tagName: string }[] = [];
        const entries: XmlTocEntry[] = [];
        const maxEntries = 300;

        for (let lineIndex = 0; lineIndex < lines.length; lineIndex += 1) {
            const line = lines[lineIndex];
            const matches = line.match(/<[^>]+>/g);

            if (!matches) continue;

            for (const token of matches) {
                const trimmedToken = token.trim();

                if (
                    !trimmedToken ||
                    trimmedToken.startsWith('<?') ||
                    trimmedToken.startsWith('<!--') ||
                    trimmedToken.startsWith('<!')
                ) {
                    continue;
                }

                const closingTagMatch = trimmedToken.match(/^<\s*\/\s*([\w:.-]+)[^>]*>$/);
                if (closingTagMatch) {
                    const closingTag = closingTagMatch[1];
                    const stackIndex = stack.map((item) => item.tagName).lastIndexOf(closingTag);

                    if (stackIndex >= 0) {
                        stack.splice(stackIndex, 1);
                    }

                    continue;
                }

                const openTagMatch = trimmedToken.match(/^<\s*([\w:.-]+)(\s[^>]*)?\s*(\/?)>$/);
                if (!openTagMatch) {
                    continue;
                }

                const tagName = openTagMatch[1];
                const isSelfClosing = openTagMatch[3] === '/';
                const level = stack.length;
                const parentId = stack.length > 0 ? stack[stack.length - 1].id : null;
                const path = [...stack.map((item) => item.tagName), tagName].join('/');
                const id = `${tagName}-${lineIndex + 1}-${entries.length}`;

                entries.push({
                    id,
                    label: tagName,
                    level,
                    lineNumber: lineIndex + 1,
                    path,
                    parentId,
                    hasChildren: false,
                });

                if (!isSelfClosing) {
                    stack.push({ id, tagName });
                }

                if (entries.length >= maxEntries) {
                    const parentIds = new Set(entries.filter((entry) => entry.parentId).map((entry) => entry.parentId));
                    const collapsedState: Record<string, boolean> = {};

                    entries.forEach((entry) => {
                        entry.hasChildren = parentIds.has(entry.id);
                        if (entry.hasChildren) {
                            collapsedState[entry.id] = true;
                        }
                    });

                    xmlTableOfContents.value = entries;
                    collapsedTocEntries.value = collapsedState;
                    return;
                }
            }
        }

        const parentIds = new Set(entries.filter((entry) => entry.parentId).map((entry) => entry.parentId));
        const collapsedState: Record<string, boolean> = {};

        entries.forEach((entry) => {
            entry.hasChildren = parentIds.has(entry.id);
            if (entry.hasChildren) {
                collapsedState[entry.id] = true;
            }
        });

        xmlTableOfContents.value = entries;
        collapsedTocEntries.value = collapsedState;
    }

    function formatXML(xml: string): string {
        try {
            if (!xml || typeof xml !== 'string') {
                return '';
            }

            const trimmedXml = xml.trim();

            if (!trimmedXml) {
                return '';
            }

            const hasXmlDeclaration = trimmedXml.startsWith('<?xml');

            let formatted = '';
            let indent = '';

            const xmlNodes = trimmedXml.split(/>\s*</);
            xmlNodes.forEach(function (node, index) {
                if (index === 0 && node.includes('?xml') && !hasXmlDeclaration) {
                    return;
                }

                if (node.match(/^\/\w/)) {
                    indent = indent.substring(2);
                }

                if (index === 0) {
                    formatted += '<' + node + '>\n';
                } else {
                    formatted += indent + '<' + node + '>\n';
                }

                if (node.match(/^<?\w[^>]*[^/]$/) && !node.startsWith('?')) {
                    indent += '  ';
                }
            });

            return formatted.substring(1, formatted.length - 2);
        } catch (e) {
            console.error('Error formatting XML:', e);
            return xml;
        }
    }

    function highlightXml(): void {
        if (!xmlContent.value) {
            formattedXml.value = '';
            return;
        }

        try {
            const formatted = formatXML(xmlContent.value);

            // Apply syntax highlighting using Prism
            if (Prism && Prism.highlight) {
                formattedXml.value = Prism.highlight(formatted, Prism.languages.markup || {}, 'markup').trimStart();
            } else {
                formattedXml.value = formatted;
                console.warn('Prism highlighting not available');
            }
        } catch (e) {
            console.error('Error highlighting XML:', e);
            formattedXml.value = xmlContent.value || '';
        }
    }

    async function copyToClipboard(): Promise<void> {
        if (xmlContent.value) {
            try {
                await navigator.clipboard.writeText(xmlContent.value);
                hasCopied.value = true;
                setTimeout(() => {
                    hasCopied.value = false;
                }, 2000);
            } catch (err) {
                console.error('Failed to copy XML to clipboard', err);
            }
        }
    }

    function downloadXml(): void {
        if (xmlContent.value) {
            const blob = new Blob([xmlContent.value], { type: 'application/xml' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `${props.submodelElementData.idShort || 'download'}.xml`;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
        }
    }

    async function initialize(): Promise<void> {
        if (!props.submodelElementData || !props.submodelElementData.path) {
            xmlContent.value = '';
            error.value = 'No file path provided';
            return;
        }

        loading.value = true;
        error.value = null;
        xmlContent.value = '';

        try {
            const fileBlob = await fetchAttachmentFile(props.submodelElementData.path);

            if (!fileBlob) {
                error.value = 'Failed to load XML file';
                return;
            }

            // Convert blob to text
            if (fileBlob instanceof Blob) {
                // Read the blob as text
                const text = await fileBlob.text();
                xmlContent.value = text;
            } else {
                console.error('Expected a Blob, but received:', fileBlob);
            }

            highlightXml();
        } catch (e) {
            console.error('Error loading XML file:', e);
            error.value = `Error loading XML file: ${e instanceof Error ? e.message : 'Unknown error'}`;
        } finally {
            loading.value = false;
        }
    }

    function syncScroll(): void {
        if (showLineNumbers.value && lineNumbersContainer.value && xmlContainer.value) {
            lineNumbersContainer.value.scrollTop = xmlContainer.value.scrollTop;
        }
    }
</script>

<style scoped>
    .xml-container {
        max-height: 600px;
        height: 600px;
        border-radius: 4px;
        background-color: #f5f5f5;
        display: flex;
        position: relative;
        overflow: hidden;
        box-sizing: border-box;
    }

    .xml-toc {
        width: 260px;
        min-width: 220px;
        border-right: 1px solid #ccc;
        background-color: #fafafa;
        overflow-y: auto;
        overflow-x: hidden;
        height: 100%;
        box-sizing: border-box;
        padding: 8px 0;
    }

    .xml-toc-title {
        font-size: 13px;
        font-weight: 600;
        color: #555;
        text-transform: uppercase;
        letter-spacing: 0.4px;
        padding: 0 10px 8px 10px;
    }

    .xml-toc-item {
        display: flex;
        align-items: center;
        gap: 4px;
        padding-right: 6px;
    }

    .xml-toc-toggle {
        border: none;
        background: transparent;
        width: 24px;
        min-width: 24px;
        height: 28px;
        display: inline-flex;
        align-items: center;
        justify-content: center;
        cursor: pointer;
        color: #555;
    }

    .xml-toc-toggle:hover {
        color: #0d47a1;
    }

    .xml-toc-toggle-placeholder {
        width: 24px;
        min-width: 24px;
        height: 28px;
    }

    .xml-toc-link {
        width: 100%;
        border: none;
        background: transparent;
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 8px;
        padding: 6px 8px;
        color: #333;
        text-align: left;
        cursor: pointer;
        font-size: 13px;
        border-radius: 4px;
    }

    .xml-toc-link:hover {
        background-color: rgba(25, 118, 210, 0.1);
    }

    .xml-toc-item-active {
        background-color: rgba(25, 118, 210, 0.16);
        color: #0d47a1;
        font-weight: 600;
    }

    .xml-toc-label {
        overflow: hidden;
        text-overflow: ellipsis;
        white-space: nowrap;
    }

    .xml-toc-line {
        font-size: 12px;
        color: #777;
        flex-shrink: 0;
    }

    .line-numbers {
        padding: 16px 8px 16px 8px;
        text-align: right;
        background-color: #e0e0e0;
        border-right: 1px solid #ccc;
        color: #666;
        user-select: none;
        width: 64px;
        min-width: 64px;
        flex-shrink: 0;
        font-size: 14px;
        line-height: 1.5;
        overflow-x: hidden;
        overflow-y: hidden;
        max-height: 600px;
        height: 100%;
        box-sizing: border-box;
    }

    .line-numbers > div {
        height: 21px;
        line-height: 21px;
        padding: 0;
        margin: 0;
    }

    .highlighted-line {
        background-color: rgba(255, 213, 79, 0.3);
        font-weight: bold;
    }

    :deep(.token) {
        line-height: 21px;
    }

    :deep(code) {
        line-height: 21px;
    }

    .xml-content {
        margin: 0;
        padding: 0px 16px 0px 16px;
        white-space: pre;
        word-wrap: normal;
        font-size: 14px;
        line-height: 21px;
        flex-grow: 1;
        overflow: auto;
        height: 100%;
        max-height: 600px;
        box-sizing: border-box;
    }

    .word-wrap-enabled .xml-content {
        white-space: pre-wrap;
        word-wrap: break-word;
    }

    .xml-content code {
        display: block;
        height: 100%;
        box-sizing: border-box;
        margin-top: -6px;
        padding: 0;
        line-height: inherit;
    }

    .error-message {
        color: #f44336;
    }

    :deep(.token.tag) {
        color: #905;
    }

    :deep(.token.attr-name) {
        color: #690;
    }

    :deep(.token.attr-value) {
        color: #07a;
    }

    :deep(.token.string) {
        color: #07a;
    }

    :deep(.token.comment) {
        color: #999;
    }
</style>
