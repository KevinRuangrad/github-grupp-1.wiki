# The project uses the NASA API to fetch data. The main functions for fetching data are [fetchWithRetry] and [fetchNasaData].

async function fetchWithRetry(url, retries = 3, delay = 1000) {
  for (let i = 0; i < retries; i++) {
    try {
      const response = await fetch(url);
      if (!response.ok)
        throw new Error(`HTTP error! status: ${response.status}`);
      return await response.json();
    } catch (error) {
      if (i < retries - 1) {
        console.warn(`Retrying (${i + 1}/${retries})...`);
        await new Promise((resolve) => setTimeout(resolve, delay));
      } else {
        throw error;
      }
    }
  }
}

async function fetchNasaData(endpoint, params = {}) {
  const urlParams = new URLSearchParams({
    api_key: API_KEY,
    ...params,
  });
  const url = `${BASE_NASA_URL}${endpoint}?${urlParams}`;
  return await fetchWithRetry(url);
}